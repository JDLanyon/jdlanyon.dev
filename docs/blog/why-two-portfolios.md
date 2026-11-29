---
title: Two Portfolios, One Design System
date: 2026-11-29
description: Why jdlanyon.dev and sausytime.com are separate sites and how lotus-library makes running both sustainable.
tags: ["meta", "design", "architecture", "lotus-library"]
---

# Two Portfolios, One Design System

I run two portfolio sites. [jdlanyon.dev](https://jdlanyon.dev) is the programming one. [sausytime.com](https://sausytime.com) is the design one.

People have asked why I didn't just put everything on one site and tbh a single site would have made both readers sift through the other's noise. A tech enthusiast probably wants to see my past software projects and a design client wants to see my design work.

## What each site actually is

[jdlanyon.dev](https://jdlanyon.dev) is built with VitePress where markdown files statically generated into HTML. It has [/projects](https://jdlanyon.dev/projects), [/blog](https://jdlanyon.dev/blog) and [/resume](https://jdlanyon.dev/resume). The resume page is ATS-friendly and there's a PDF download sitting next to it. The blog is written in markdown and synced from Obsidian.

[sausytime.com](https://sausytime.com) is Next.js, deployed on Cloudflare. It carries the motion graphics work, the visual design case studies and stuff that doesn't quite fit in a technical portfolio.

Both started in March 2025, with progress on the software portfolio occuring after the design one. Both cross-link to each other so if you land on one and are interested in the other, there's a link to the other site.

## The split is by reader, not by content

A single site with two sections, a `/design` route and a `/code` route, is one build pipeline but I think two sites are cooler. I chose two because each site then gets to be narrow and relevant. The programming portfolio doesn't need to explain what a motion graphics snippet is and the design portfolio doesn't need to explain what a CI/CD pipeline does.

The cost is two sites to maintain however since both are static, said cost is only for the domain. Two build pipelines, two deploy targets, two sets of content to keep current where each site stays focused on one thing.

## lotus-library is why this works

Running two sites would be exhausting if I had to build every component twice. Thankfully I don't (anymore lol).

[lotus-library](https://github.com/JDLanyon/lotus-library) is my design system. It ships React and Vue bindings from a single source. The same button, the same card, the same modal. One set of components with two framework adapters.

both import it through `@jdlanyon/lotus-library` from GitHub Packages. The Vue bindings get registered in `docs/.vitepress/theme/index.ts` and every markdown file can use them, sausytime.com consumes the React bindings.

When I change a component in lotus-library, both sites pick it up. When I add a new one, both sites can use it.

You can see every component in action at the [lotus-library Storybook](https://lotus-library.jdlanyon.dev) page. Buttons, cards, modals, the glitch components. The whole system, rendered live. The main trade-off is that lotus-library has to be good enough to serve both sites along with another soon (stay tuned 👀), though I'll probably be sticking to these two frameworks for a while.

## What the two-site setup actually does

The jdlanyon.dev build runs `fetch-readmes.mjs`, then `build-docs.mjs`, then `cleanup-auto.mjs`, then deploys to Cloudflare Pages as does sausytime.com.

If I want to ship a change to lotus-library, I publish a new version and both sites update on their next build. That's the benefit of the shared library, a version bump propagates to both sites and the code nice and readable.

The alternative is maintaining two sets of components that could drift apart. A button on jdlanyon.dev that looks slightly different from a button on sausytime.com is a bug I'd have to fix twice.

## What I'm working on

Both sites are live and growing. jdlanyon.dev just got clickable hex colour swatches in the blog and sausytime.com is waiting for further graphics work to be published.

The two sites allows me to keep each narrow and the shared library means I only build components once. That combination is what makes running two portfolios under different frameworks sustainable.