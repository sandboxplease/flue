---
{
  "kind": "sandbox",
  "version": 1,
  "website": "https://sandboxplease.com"
}
---

# Add a Flue Sandbox Adapter: SandboxPlease

You are an AI coding agent installing the SandboxPlease sandbox adapter for a
Flue project. Follow these instructions exactly. Confirm with the user only
when something is genuinely ambiguous (e.g. an unusual project layout).

## What this adapter does

Wraps an already-created SandboxPlease sandbox (created with the user's own
`sandboxplease` SDK client) into Flue's `SandboxFactory` interface. The user
owns the sandbox lifecycle; this adapter just adapts the sandbox.

SandboxPlease creates sandboxes on several providers (E2B, Blaxel, Fly.io
Sprites, Northflank, Tensorlake, onshore.sh and others, plus Daytona and Modal
with your own keys) behind one API and one API key. The create call picks the
provider: `sandbox: 'auto'` (default), a provider id such as `'e2b'`, or a
provider and size such as `'e2b/large'`, with optional `provider` routing
preferences and fallbacks. Usage is billed as pay-as-you-go credits, or runs
on the user's own provider keys. The default `sandboxplease/base` template is
the same Ubuntu image with Python, Node, and Bun on every provider, with
`/home/user` as its home directory.

## Where to write the file

Select the first existing source directory: `<root>/.flue/`, then `<root>/src/`,
then `<root>/`. Write the adapter to `<source-dir>/sandboxes/sandboxplease.ts`.

If neither feels right (uncommon layout, multiple workspaces, etc.), ask the
user before writing.

Create any missing parent directories.

## File contents

Write this file verbatim. Do not "improve" it — it conforms to the published
`SandboxDriver` contract.

```ts
// flue-blueprint: sandbox/sandboxplease@1
/**
 * SandboxPlease adapter for Flue.
 *
 * Wraps an already-created SandboxPlease sandbox into Flue's SandboxFactory
 * interface. The user creates and configures the sandbox using the
 * `sandboxplease` SDK directly — Flue just adapts it.
 *
 * @example
 * ```typescript
 * 'use agent';
 * import { SandboxPlease } from 'sandboxplease';
 * import { useModel, useSandbox } from '@flue/runtime';
 * import { sandboxplease } from './sandboxes/sandboxplease';
 *
 * export function Assistant() {
 *   useModel('anthropic/claude-sonnet-4-6');
 *   useSandbox({
 *     // Lazy, per the SandboxFactory contract: constructing this object is
 *     // cheap; the expensive sandbox creation happens once, inside
 *     // createSandbox(), at initialization — never on a re-render.
 *     // The SDK reads SANDBOXPLEASE_API_KEY from the environment.
 *     async createSandbox(options) {
 *       const sandbox = await new SandboxPlease().sandboxes.create();
 *       return sandboxplease(sandbox).createSandbox(options);
 *     },
 *   });
 *   return 'You are a helpful assistant with a full sandbox.';
 * }
 * ```
 */
import { sandboxFromDriver, SandboxDiedError } from '@flue/runtime';
import type { SandboxDriver, SandboxFactory, Sandbox, FileStat } from '@flue/runtime';
import { ProviderError, SandboxEndedError } from 'sandboxplease';
import type { Sandbox as SandboxPleaseSandbox } from 'sandboxplease';

export interface SandboxPleaseAdapterOptions {
	/**
	 * Default working directory for `exec()` calls when the caller doesn't
	 * pass one, and the directory Flue resolves relative session paths
	 * against. Defaults to "/home/user", the home directory of the default
	 * `sandboxplease/base` template. Set it when the sandbox was created
	 * from another template or image.
	 */
	cwd?: string;
}

/**
 * Quote a string for safe inclusion in a shell command.
 */
function shellQuote(value: string): string {
	return `'${value.replace(/'/g, `'\\''`)}'`;
}

/**
 * Implements SandboxDriver by wrapping the `sandboxplease` TypeScript SDK.
 *
 * The SDK's `files` module covers whole-file reads and writes and directory
 * listings (`read`, `readBytes`, `write`, `list`), so those map directly.
 * `write` creates parent directories. `stat`, `exists`, `mkdir`, and `rm`
 * have no file-API equivalent and run as shell commands through
 * `sandbox.exec()`, which keeps Flue's `FileStat` and option semantics exact.
 *
 * `sandbox.exec()` runs a shell command, streams its output, and returns
 * `{ stdout, stderr, exitCode }` for any exit code. Its `timeout` is in
 * seconds, so the adapter rounds Flue's millisecond `timeoutMs` up to whole
 * seconds. When the provider stops a command at that deadline, the SDK
 * rejects with a `ProviderError`; a `ProviderError` that arrives after
 * `timeoutMs` has elapsed resolves as `exitCode: 124` with the output
 * streamed so far, following the `timeout(1)` convention. The SDK takes no
 * AbortSignal, so `signal` is not forwarded; `sandboxFromDriver` owns
 * caller-facing abort.
 *
 * When the sandbox has ended (killed, timed out, or idle-killed), SDK calls
 * reject with `SandboxEndedError`; the adapter rethrows it as Flue's
 * `SandboxDiedError` so shell classification reports an infrastructure
 * failure.
 */
class SandboxPleaseSandboxDriver implements SandboxDriver {
	constructor(private sandbox: SandboxPleaseSandbox) {}

	private async guarded<T>(operation: string, call: () => Promise<T>): Promise<T> {
		try {
			return await call();
		} catch (error) {
			if (error instanceof SandboxEndedError) {
				throw new SandboxDiedError({ operation, reason: 'stopped' });
			}
			throw error;
		}
	}

	async readFile(path: string): Promise<string> {
		return this.guarded('readFile', () => this.sandbox.files.read(path));
	}

	async readFileBuffer(path: string): Promise<Uint8Array> {
		return this.guarded('readFile', () => this.sandbox.files.readBytes(path));
	}

	async writeFile(path: string, content: string | Uint8Array): Promise<void> {
		await this.guarded('writeFile', () => this.sandbox.files.write(path, content));
	}

	async stat(path: string): Promise<FileStat> {
		const result = await this.runShell('stat', `stat -c '%F|%s|%Y' ${shellQuote(path)}`);
		if (result.exitCode !== 0 || !result.stdout.trim()) {
			throw new Error(
				`[flue:sandboxplease] stat failed for ${path}: ` +
					(result.stderr || result.stdout || `exit ${result.exitCode}`),
			);
		}
		const fields = result.stdout.trim().split('|');
		const [type, sizeStr, mtimeStr] = fields;
		const size = Number(sizeStr);
		const mtimeSecs = Number(mtimeStr);
		const mtime = new Date(mtimeSecs * 1000);
		if (
			fields.length !== 3 ||
			!sizeStr ||
			!mtimeStr ||
			!Number.isSafeInteger(size) ||
			size < 0 ||
			!Number.isSafeInteger(mtimeSecs) ||
			!Number.isFinite(mtime.getTime())
		) {
			throw new Error(`[flue:sandboxplease] malformed stat output for ${path}`);
		}
		return {
			isFile: type === 'regular file' || type === 'regular empty file',
			isDirectory: type === 'directory',
			isSymbolicLink: type === 'symbolic link',
			size,
			mtime,
		};
	}

	async readdir(path: string): Promise<string[]> {
		const entries = await this.guarded('readdir', () => this.sandbox.files.list(path));
		return entries.map((entry) => entry.name);
	}

	async exists(path: string): Promise<boolean> {
		const result = await this.runShell('exists', `test -e ${shellQuote(path)}`);
		return result.exitCode === 0;
	}

	async mkdir(path: string, options?: { recursive?: boolean }): Promise<void> {
		const cmd = options?.recursive ? `mkdir -p ${shellQuote(path)}` : `mkdir ${shellQuote(path)}`;
		const result = await this.runShell('mkdir', cmd);
		if (result.exitCode !== 0) {
			throw new Error(
				`[flue:sandboxplease] mkdir failed for ${path}: ` +
					(result.stderr || result.stdout || `exit ${result.exitCode}`),
			);
		}
	}

	async rm(path: string, options?: { recursive?: boolean; force?: boolean }): Promise<void> {
		const flags = `${options?.recursive ? 'r' : ''}${options?.force ? 'f' : ''}`;
		const flagArg = flags ? ` -${flags}` : '';
		const result = await this.runShell('rm', `rm${flagArg} ${shellQuote(path)}`);
		if (result.exitCode !== 0) {
			throw new Error(
				`[flue:sandboxplease] rm failed for ${path}: ` +
					(result.stderr || result.stdout || `exit ${result.exitCode}`),
			);
		}
	}

	async exec(
		command: string,
		options?: {
			cwd?: string;
			env?: Record<string, string>;
			timeoutMs?: number;
			signal?: AbortSignal;
		},
	): Promise<{ stdout: string; stderr: string; exitCode: number }> {
		return this.runShell('exec', command, options);
	}

	private async runShell(
		operation: string,
		command: string,
		options?: {
			cwd?: string;
			env?: Record<string, string>;
			timeoutMs?: number;
		},
	): Promise<{ stdout: string; stderr: string; exitCode: number }> {
		const timeoutMs = options?.timeoutMs;
		let stdout = '';
		let stderr = '';
		const started = Date.now();
		try {
			const result = await this.guarded(operation, () =>
				this.sandbox.exec(command, {
					cwd: options?.cwd,
					env: options?.env,
					timeout: timeoutMs !== undefined ? Math.ceil(timeoutMs / 1000) : undefined,
					onStdout: (data) => {
						stdout += data;
					},
					onStderr: (data) => {
						stderr += data;
					},
				}),
			);
			return {
				stdout: result.stdout,
				stderr: result.stderr,
				exitCode: result.exitCode,
			};
		} catch (error) {
			if (
				error instanceof ProviderError &&
				timeoutMs !== undefined &&
				Date.now() - started >= timeoutMs
			) {
				return {
					stdout,
					stderr: `${stderr}Command timed out after ${timeoutMs}ms.\n`,
					exitCode: 124,
				};
			}
			throw error;
		}
	}
}

/**
 * Create a Flue sandbox factory from a created SandboxPlease sandbox.
 * The user owns the sandbox lifecycle; Flue wraps it into a Sandbox
 * for agent use.
 */
export function sandboxplease(
	sandbox: SandboxPleaseSandbox,
	options?: SandboxPleaseAdapterOptions,
): SandboxFactory {
	return {
		async createSandbox(): Promise<Sandbox> {
			const sandboxCwd = options?.cwd ?? '/home/user';
			const driver = new SandboxPleaseSandboxDriver(sandbox);
			return sandboxFromDriver(driver, sandboxCwd);
		},
	};
}
```

## Required dependencies

This adapter imports from `sandboxplease`, so the user's project needs to
depend on it directly. If their `package.json` does not already list it, add
it:

```bash
npm install sandboxplease@^0.5.0
```

(Use the user's package manager — `pnpm add`, `yarn add`, etc. if their
lockfile indicates a different one.)

## Authentication

This adapter needs `SANDBOXPLEASE_API_KEY` at runtime. **Never invent a value
for it** — it must come from the user.

API keys are issued from the SandboxPlease dashboard at
`https://sandboxplease.com/settings/keys`. The SDK reads `SANDBOXPLEASE_API_KEY` from the
environment; pass `new SandboxPlease({ apiKey })` only when the key lives
somewhere else.

Use your judgment for where the secret should live. The project's
conventions, an `AGENTS.md`, or an existing setup (`.env`, `.dev.vars`, a
secret manager, CI vars, etc.) will usually tell you the right answer. If
nothing in the project gives you a clear signal, ask the user instead of
guessing.

For reference: `flue run` loads the project's `.env` by default, and
`--env <file>` selects one alternate `.env`-format file. `vite dev` and the
built server read the shell environment (`process.env`).

## Wiring it into an agent

Here's what using this adapter looks like inside a Flue agent. If the
user is already working on an agent that this adapter is meant to plug
into, you can finish that work by wiring the adapter into it. Otherwise,
share this snippet so they can wire it up themselves.

```ts
'use agent';
import { SandboxPlease } from 'sandboxplease';
import { useModel, useSandbox } from '@flue/runtime';
import { sandboxplease } from '../sandboxes/sandboxplease'; // adjust path to match the user's layout

export function Assistant() {
	useModel('anthropic/claude-sonnet-4-6');
	useSandbox({
		// Lazy, per the SandboxFactory contract: constructing this object is
		// cheap; the expensive sandbox creation happens once, inside
		// createSandbox(), at initialization — never on a re-render.
		// The SDK reads SANDBOXPLEASE_API_KEY from the environment.
		async createSandbox(options) {
			const sandbox = await new SandboxPlease().sandboxes.create({
				size: 'standard',
				timeout: 3600,
			});
			return sandboxplease(sandbox).createSandbox(options);
		},
	});
	return 'You are a helpful assistant with a full sandbox.';
}
```

The `'use agent'` directive at the top is what registers the module with
the application. Mount `createAgentRouter(...)` (from `@flue/runtime/routing`) in
`app.ts` only if the agent needs
an HTTP endpoint — `flue run` and `dispatch()` work without a mount.

`timeout` is the sandbox lifetime in seconds; SandboxPlease kills the
sandbox when it expires. Call `sandbox.kill()` when the application is done
with it. Other create fields the user may want: `sandbox` (`'auto'`, a
provider id, or `'<provider>/<size>'`), `provider` (routing preferences such
as `{ only: ['e2b', 'blaxel'], allow_fallbacks: true }`), `idleTimeout`,
`template` (a template name or a public container image), and `env`. If the
template is not `sandboxplease/base`, pass the image's working directory as
`sandboxplease(sandbox, { cwd: '/workspace' })`.

## Verify

1. Run the user's typechecker (`npx tsc --noEmit` is a safe default) and
   confirm the new file has no errors.
2. Confirm the import path you used for the adapter matches where you
   actually wrote the file.
3. Tell the user the next steps: install `sandboxplease` (if you didn't),
   make sure `SANDBOXPLEASE_API_KEY` is available at runtime (per the
   Authentication section above), and run
   `flue run <path-to-the-agent-module> --message "..."` (or `vite dev` for
   the full application) to try it.

When updating an existing integration, inspect and compare it against this complete current blueprint, apply every relevant change while preserving customizations, and then add or update the marker in the primary marked file. This comparison is required when the marker is missing.

## Upgrade Guide

### Version 1 — 2026-12-07

Initial version.
