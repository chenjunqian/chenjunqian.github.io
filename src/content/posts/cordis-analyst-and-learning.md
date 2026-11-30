---
title: "First Look at Cordis and DSH"
description: "Analysing Cordis and learning what it is and how it works"
date: 2026-12-01
author: "Junqian Chen"
tag: "Notes"
cover: "/images/covers/cordis-analyst-and-learning.jpg"
coverAlt: "Isometric architectural cutaway on a dark slate dot-grid: a central seven-module indigo and teal kernel core wired to a fiber conduit inside a dark chassis, surrounded by slotted plugin cartridges—including a sidebar-and-chart UI block—with one plugin mounting downward into an open slot and another lifting cleanly out on the opposite side"
coverWidth: 1600
coverHeight: 900
featured: false
draft: false
---

DeepSeek Harness's slogan is that everything is a plugin. I have always been curious about how that plugin system is designed and how it works. The Eclipse team absorbed the experience and made VS Code a success through its plugin — or extension — system, and DSH now attracts a lot of users the same way.

So how does DSH make everything a plugin, and how do you implement a plugin for DSH?

I know users can just use Creator mode in DSH to build a plugin for themselves, but as a software engineer from long before the AI era, I still want to understand this from the source code.

I just asked an AI agent that had the Cordis and DSH source code. Following the agent through the project and the code is much faster, and also much more superficial: it feels like I understand, but I don't. I just try to adopt how to learn the new things that AI created, should really need to read the source code or just the concept?

## Cordis

[Cordis](https://github.com/cordiverse/cordis) is the framework under DSH. It calls itself a *meta-framework of spatiotemporal composability* — a framework for building frameworks.

<figure>
  <img src="/images/posts/cordis-analyst-and-learning/core-kernel-graph.png" alt="Cordis kernel: Context, Fiber, RegistryService, ReflectService, Service, EventsService, LoggerService, and the FiberState lifecycle from PENDING to FAILED" width="2600" height="1850" loading="lazy" />
  <figcaption>The kernel is small enough to draw: seven primitives, and a Fiber that walks PENDING → LOADING → ACTIVE → UNLOADING → DISPOSED, or FAILED if `apply` throws.</figcaption>
</figure>

The two core things in implementing a plugin are the `apply` function and the `Context`.

- `ctx.effect(() => { ... return () => cleanup() })` — manages side effects such as timers, connections, and subscriptions, and automatically cleans them up in reverse order when the plugin is deactivated or hot-reloaded.
- `ctx.on(event, listener)` / `ctx.once(...)` — subscribes to events bound to the current plugin's lifecycle, and automatically detaches the listeners on disposal.
- `ctx.inject(['optionalService'], (ctx) => { ... })` — declares a local or optional dependency, running the callback only once the specified service is available, without blocking the main plugin.
- `ctx.use(subPlugin, config)` — composes and mounts a child plugin under the current plugin's context.
- `ctx.provide('myService', instance)` — registers and exposes a new service on the context (useful when you are not extending the `Service` base class).
- `ctx.logger.info` / `.warn` / `.error(...)` — outputs structured logs tagged with the current plugin's context name.
- `ctx.on('internal/update', (config, next) => ...)` — intercepts hot config updates so you can update internal state in place instead of restarting the whole plugin.
- `ctx.slots.inject(key, callback)` — (DSH client UI) waits for a UI slot declaration to become available and runs the registration callback inside a lifecycle-bound `ctx.effect()`, cleaning up when either the slot or the plugin unloads.
- `ctx.slots.register(options, component)` / `ctx.slots.registerFactory(options, component)` — (DSH client UI) registers a React component (or a reusable component factory) into a declared slot, optionally declaring child slots that other plugins can extend.
- `ctx.slots.subscribe(key, listener)` / `ctx.slots.entriesOfSlot(key)` — (DSH client UI) subscribes to registration changes on a slot, and reads that slot's currently active entries (e.g. `id`, `order`, `label`).

A very simple example of implementing a plugin that adds a page to DSH's left sidebar:

```ts
import React from 'react'

export const name = 'my-dashboard'
export const inject = ['slots']

const PANEL_ID = 'my-dashboard'

export function apply(ctx: any) {
  ctx.slots.inject('sidebar.panellist', () => {
    // 1. Register the workspace page
    const offPanel = ctx.slots.register(
      { name: 'main', key: PANEL_ID },
      () => <div style={{ padding: 24 }}><h1>My Customize Page</h1></div>,
    )

    // 2. Register the left sidebar entry button (its id must equal the main key)
    const offRow = ctx.slots.register(
      {
        name: 'sidebar.panellist',
        id: PANEL_ID,
        order: 20, // lower numbers come first
        label: () => 'My Dashboard',
      },
      () => <span>📊</span>, // sidebar icon component
    )

    // return a function that removes the entry and the page when the plugin is uninstalled
    return () => {
      offRow?.()
      offPanel?.()
    }
  })
}
```

---

The way Cordis and DSH implement the plugin system reminds me of NestJS. How NestJS registers and loads components is quite similar, and the two share a lot of architectural design.

