---
title: Lotus Library, a dual-framework front-end component package
date: 2026-10-22
description: A design system that ships React and Vue 3 bindings from one source, with identical props and class names, published as @jdlanyon/lotus-library.
tags:
  - React
  - Vue 3
  - TypeScript
  - tsup
  - Storybook
  - Vitest
  - Cloudflare Pages
---
## What it is

Lotus Library is my design system containing cards, panels, buttons, tags, glitch effects, modals and other site components in monochrome. It ships React and Vue 3 bindings from one package,`@jdlanyon/lotus-library` contains matching props, class names and behaviour. Components renders in both frameworks and a host can move one between a React app and a Vue app by changing only the import.

## Why I built it

 After building the design portfolio in Next.js I deployed a more refined VitePress rewrite with an upcoming project for an established sport club coming soon. These custom sites need the same cards, buttons and modals and I was writing them twice (which gave me a handle on Vue to be fair). This library is the one place those components live now and it's the thing I'll keep using for personal frontend work. It's designed to be adopted and extended, but we'll see as I continue to build with it.

## Stack and structure

TypeScript is used throughout with optional peers for React 18 and Vue 3.3, tsup for the build, Storybook for the showcase, Vitest for tests and Cloudflare Pages for hosting.

The repo splits into three layers:

- **`src/core`** holds the framework-agnostic parts: `utils.ts`, `markdown.ts`, `projects.ts`, `glitch.ts`, `types.ts`, plus `components.css` and `theme.css`. It has no DOM or framework dependency and it's unit-tested.
- **`src/react` and `src/vue`** hold the bindings. Every component exists with bindings for both, with the same prop names in camelCase and the same class names.
- **`stories`** holds the Storybook stories, one file per component with a `Welcome` landing page.

`src/core/adapter.ts` defines the seam for routing and images. Components render a native `<a>` and `<img>` by default or whatever the host's adapter supplies. The Next.js provider lives in `src/react/next.tsx` and routes through `next/link` and `next/image`; the Vue side exposes `provideLotusAdapter` and `createLotusAdapter`.

## Notable decisions

**Dual bindings from one source.** Every component ships in React and Vue with identical prop names, class names and behaviour. The cost is that every feature gets built twice and the Vue glitch wrapper had to mirror the React DOM exactly so the two render the same tree. That cost is the point: I write a component once conceptually and get it in both sites and the parity rule is what keeps the two from drifting.

**A framework-agnostic core.** Pure helpers live in `src/core` and are tested with Vitest in a plain node environment. Anything touching the DOM or a framework goes through the adapter. The cost is an extra indirection between a component and its logic. The payoff is that the URL resolution, markdown parsing and glitch maths are tested once and shared by both frameworks.

**Optional peer dependencies.** React, Vue, Next, `lucide-react`, `lucide-vue-next`, `@icons-pack/react-simple-icons` and `vue-simple-icons` are all peers and all marked optional in `peerDependenciesMeta`. A Vue-only host doesn't install React; a host that doesn't use icons doesn't install the icon packs. The cost is that I can't assume any of them are present at runtime, so the components guard for them. That's the price of a package that installs cleanly into either kind of app.

**An explicit exports map built by tsup.** `package.json` exposes `.`, `./react`, `./react/next`, `./vue`, `./style.css` and `./package.json`, each with its own `import` and `require` conditions and its own types. The React entry carries a `"use client"` banner, re-added in `tsup.config.ts` because esbuild strips per-file directives while bundling, so Next server components can import it directly. The cost is a build config that has to know about every entry point and every condition. The payoff is that hosts import exactly the surface they need and nothing else.

**A separate Vue CSS fold step.** tsup runs its configs concurrently, so a CSS post-processing step in `onSuccess` finishes long before the Vue scoped CSS lands. `scripts/fold-vue-css.mjs` runs after tsup exits and folds the Vue CSS into the single `dist/lotus.css`. The cost is one more script in `build:lib`. The payoff is one stylesheet a host imports once, with no ordering surprises.

## Where it is going

The next thing is to merge `Card` and `Panel` into one component with a `variant` prop. They're already the same primitive underneath: both resolve thumbnails through `resolveThumbnail` and share the same CSS tokens. `Panel` is the image-led preset and `Card` is the content preset and a `variant` makes that explicit instead of leaving two components to keep in sync.

After I'll be extending the component set and the Storybook showcase as I continue making websites beautiful again. Lotus Library is what my blog, my design portfolio and current super secret project imports and the workflow ties nicely with one source, 10/10 would recommend.

## Links

- Storybook preview site, every component in action: https://lotus-library.jdlanyon.dev
- Source: https://github.com/JDLanyon/lotus-library
- Blog: https://jdlanyon.dev/blog/lotus-library
- Programming portfolio: https://jdlanyon.dev
- Design portfolio: https://sausytime.com
