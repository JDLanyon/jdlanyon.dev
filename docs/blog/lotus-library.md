---
title: "Dual-Framework Frontend Component Library"
date: 2026-11-02
description: "How lotus-library ended the duplication between my blog and my portfolio and why one component working in both React and Vue was the hard part."
tags: ["design systems", "react", "vue", "typescript", "open source"]
---
I built two sites before the library that holds them together. This portfolio site runs on VitePress and my [design portfolio](https://sausytime.com) runs on Next.js. Different frameworks with consistent taste.

At first for learning purposes I was writing the same front-end components twice in two languages and watching them awkwardly drift apart.

## Same code, different language

Both sites needed a project grid. I wrote it once in React, then wrote it again in Vue. Same with the Modal and buttons which of course lead to copying my own class names by hand and hoping I got the hover states right.

Because of this I wrote [lotus-library](https://github.com/JDLanyon/lotus-library). One package, `@jdlanyon/lotus-library` that ships React and Vue 3 bindings with identical prop names with identical class names and behaviour.

## The hard part

The obvious idea is "write it in React, port it to Vue, keep them in sync by hand.", which probably works for about a week. Then you fix a hover bug in one and forget the other and now your "shared" library has two personalities.

The problem was making one component work in both frameworks without feeling bolted on, which lead me to consider what a component actually is. A button is a class name, a set of props and a click handler. None of that is React or Vue and that's the framework-agnostic `core/`.

### Core first, adapters second

Everything that can live outside a framework exists in `src/core`. The URL and thumbnail resolution is `resolveThumbnail`. The markdown extraction is `markdown.ts`. The glitch maths is `glitch.ts`. The shared prop types are `types.ts`. All of it is plain TypeScript with unit tests in `vitest` and none of it imports React or Vue.

Each framework gets a thin adapter. `src/react/adapter.tsx` and `src/vue/adapter.ts` map routing and images to the host: `next/link` and `next/image` on one side, whatever router the VitePress site provides on the other. The components render a native `<a>` and `<img>` by default and let the adapter swap them out.

### Optional peers, so Vue never installs React

The library has eight peer dependencies, 4 being icon packages lol; React, React DOM, Vue, Next, `lucide-react`, `lucide-vue-next`, `@icons-pack/react-simple-icons` and `vue-simple-icons`. Every one of them is marked `optional: true` in `peerDependenciesMeta`.

A VitePress blog installing a component library should not pull React into its `node_modules` and a Next app should not pull Vue. The optional peers mean each host installs only the framework it runs and the library still works.

### The exports map is the API

The `package.json` exports map is where the dual-framework promise actually gets kept:

```json
".": { ... },
"./react": { ... },
"./react/next": { ... },
"./vue": { ... },
"./style.css": "./dist/lotus.css"
```

`tsup` builds `dist/react` and `dist/vue` from separate entry points, with `esbuild-plugin-vue-next` compiling the `.vue` files. Each entry gets its own types: `tsc` for the React side, `vue-tsc -p tsconfig.vue.json` for the Vue side. The React bundle carries a `'use client'` banner, so a Next server component can import it directly without a hand-rolled shim.

The cost is two build pipelines, two typecheck passes and a `build:lib` script that has to run in the right order. It is `tsup`, then `fold-vue-css.mjs`, then `vue-tsc`. That order is not decorative.

### The Vue CSS fold step

Vue scoped styles are the one place the two frameworks genuinely diverge. `tsup` runs every config concurrently, so a CSS post-processing step in `onSuccess` finishes about 60ms in, while the Vue CSS lands about 2.7 seconds later.

The fold lives in `scripts/fold-vue-css.mjs`, which runs `build:lib` after `tsup` exits. It takes the Vue scoped CSS and folds it into the single `dist/lotus.css` alongside the core `theme.css` and `components.css`. One import for the host, `import '@jdlanyon/lotus-library/style.css'` and the theming tokens work the same in both frameworks.

A build script that exists purely because of a race condition in a bundler. I keep it because the alternative is asking every host to import two stylesheets and remember which one goes where which is ehh 🤷.

## Card and Panel

The library exposes three content surfaces: `Button` for small actions, `Card` for dated or tagged entries, `Panel` for image-led tiles. Card and Panel are conceptually the same primitive: a large clickable surface that opens a modal or navigates.

They now share `resolveThumbnail` and the same CSS tokens, so they look and behave alike. The next step is to fold them into one component with a `variant` prop: `variant="panel"` for image-first, `variant="card"` for content-first.

I haven't done it yet because folding two published components into one is a breaking change and the library is at 0.2.1 with real sites depending on both. New props are additive; renames need a `BREAKING CHANGE` and a version bump when I'm ready (or both will stay separate who knows).

## Where it is going

The library carries my blog, my design portfolio and my next project. Every component is in [the live Storybook](https://lotus-library.jdlanyon.dev), rendered and interactive, deployed by Cloudflare Pages on every push to `main`. You can poke at the glitch effects and the modal without cloning anything.

What is next: the Card and Panel fold into a single `variant` component. More components as the next project needs them. The same rule that got it this far, which is that React and Vue stay identical or the change does not ship.

Feel free to view the [source](https://github.com/JDLanyon/lotus-library) or the project page at [here](https://jdlanyon.dev/projects/lotus-library) :)