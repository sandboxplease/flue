---
title: SandboxPlease
description: Connect a Flue agent to a SandboxPlease sandbox.
lastReviewedAt: 2026-12-07
---

The SandboxPlease adapter adapts a created sandbox from the `sandboxplease` package into Flue's sandbox interface. SandboxPlease creates sandboxes on several providers through one API and one API key, billed as pay-as-you-go credits or run on your own provider keys. Use it when an agent needs shell commands and workspace files outside the application host and your application chooses the provider at create time.

## Quickstart

Add provider-managed Linux sandbox capability to an existing Flue project with the [SandboxPlease](https://sandboxplease.com) blueprint. Run the following command in your terminal or coding agent of choice:

```bash
flue add sandbox sandboxplease
```

## Overview

The blueprint installs `sandboxplease` when needed and creates `sandboxes/sandboxplease.ts` in your source-root. That file adapts a sandbox that your application has already created; it does not create, retain, or kill provider resources.

```ts title="<source-root>/sandboxes/sandboxplease.ts (abridged)"
// flue-blueprint: sandbox/sandboxplease@1
import { sandboxFromDriver, SandboxDiedError } from '@flue/runtime';
import type { SandboxDriver, SandboxFactory, Sandbox, FileStat } from '@flue/runtime';
import { ProviderError, SandboxEndedError } from 'sandboxplease';
import type { Sandbox as SandboxPleaseSandbox } from 'sandboxplease';

export interface SandboxPleaseAdapterOptions {
  cwd?: string;
}

class SandboxPleaseSandboxDriver implements SandboxDriver {
  constructor(private sandbox: SandboxPleaseSandbox) {}

  /* Implements file reads, writes, and readdir with sandbox.files. */

  /* Implements stat, exists, mkdir, and rm with quoted shell utilities. */

  /* Implements exec() with sandbox.exec(), rounding timeoutMs up to seconds and
     returning a provider-enforced timeout as exitCode 124. */
}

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

Pass a created SandboxPlease `Sandbox` to `sandboxplease(...)`, then pass the returned factory to the agent's `useSandbox(...)` call. Flue resolves workspace paths from `/home/user`, the home directory of the default `sandboxplease/base` template, unless you set `cwd`. Command timeouts are rounded up to whole seconds, non-zero exits are returned as results, and calls on a sandbox that has ended reject with `SandboxDiedError`. The SDK has no file metadata or delete API, so `stat`, `exists`, `mkdir`, and `rm` run `stat`, `test`, `mkdir`, and `rm` in the sandbox; images without GNU or BusyBox `stat` are not supported.

## Configure

| Variable                | Purpose                                                  |
| ----------------------- | -------------------------------------------------------- |
| `SANDBOXPLEASE_API_KEY` | **Required** — Authenticates with the SandboxPlease API. |

| Requirement                 | Purpose                                                                    |
| --------------------------- | -------------------------------------------------------------------------- |
| `sandboxplease` package     | **Required** — Provides the created sandbox adapted by Flue.               |
| Application-owned lifecycle | **Required** — Creates the sandbox and kills or retains it as appropriate. |

## Integration shape

```ts
import { SandboxPlease } from 'sandboxplease';
import { useModel, useSandbox } from '@flue/runtime';
import { sandboxplease } from '../sandboxes/sandboxplease';

export function Assistant() {
  useModel('anthropic/claude-sonnet-4-6');
  useSandbox({
    // Lazy, per the SandboxFactory contract: constructing this object is
    // cheap; the expensive sandbox creation happens once, inside
    // createSandbox(), at initialization — never on a re-render.
    async createSandbox(options) {
      const sandbox = await new SandboxPlease().sandboxes.create({
        size: 'standard',
        timeout: 3600,
      });
      return sandboxplease(sandbox).createSandbox(options);
    },
  });
}
```

Choose the provider, size, routing preferences and fallbacks (`sandbox`, `size`, `provider`), lifetime (`timeout`, `idleTimeout`), template or container image (`template`), and environment (`env`) in the create call. Flue adapts the sandbox it receives; it does not choose provider retention for you.

See [Sandboxes](/docs/guide/sandboxes/) and [Sandbox Adapter API](/docs/reference/sandbox-api/).
