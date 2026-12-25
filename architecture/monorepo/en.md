---
title: "The Monorepo"
summary: "One TypeScript codebase, two clients: how the web app and the native mobile app share their state, API layer, themes, translations, and validation as raw source, and where they deliberately part ways."
---

This document explains how one repository serves both a React web app and a React Native mobile app: the workspace mechanics, what the shared packages hold, the seams where each platform plugs in its own transport and storage, and the traps that keep the dual-React setup alive.

## The decision, briefly

Before the mobile app existed, three competing studies (React Native + Expo, Flutter, Kotlin Multiplatform) were written as advocacy pieces. The RN one won on a single observation: Beyou's business logic was already cleanly separated from the DOM, thousands of lines of pure TypeScript (state, API calls, validation, types, translations, themes as plain objects) portable with near-zero rewrites. It also named the two costs honestly up front: auth would need re-architecting for native, and every visual layer would be a rewrite. Both predictions held exactly.

## Workspace mechanics

npm workspaces (`apps/*`, `packages/*`) with Turborepo on top, and one architectural statement hiding in the build config: **shared packages have no build step**. Their package.json points main and types straight at `src/index.ts`, and both bundlers alias `@beyou/*` to raw source. Editing a shared file hot-reloads the web app through Vite and the mobile app through Metro at the same moment. Turbo's task graph exists mostly for typecheck and tests; only the web app produces a `dist/`.

```mermaid
flowchart TD
  subgraph pkgs["packages/* · raw source, no build"]
    TY["types"] --- API["api"] --- ST["state"]
    TH["theme"] --- I18["i18n"] --- VAL["validation"]
    IC["icons"] --- CT["contracts"]
  end

  subgraph web["apps/web · React 18 + Vite"]
    WA["axios adapter · redux-persist<br/>CSS variables · react-router"]
  end

  subgraph mob["apps/mobile · React 19 + Expo"]
    MA["fetch adapter · secure store<br/>NativeWind vars · expo-router"]
  end

  pkgs -->|"Vite aliases"| web
  pkgs -->|"Metro watchFolders"| mob
  SITE["site/ · marketing<br/>outside the workspace on purpose"]
```

The marketing site sits at the repo root, outside the workspace glob on purpose: it is framework-free Python-built HTML that ships to Cloudflare Pages on its own, and no root build ever touches it.

## The nine packages

| Package | Holds | The heaviest consumer |
|---------|-------|------------------------|
| types | Plain domain types and DTOs | Everything |
| api | The HttpClient interface, every API repository, error model, logging seam | The most-shared package by import count |
| state | 22 Redux slices, the root reducer, and the pure logic both apps run: gamification apply, widget ids, sorters, date helpers, the calendar's day grids, the Ideas board's drop rule and note colours, the Second Brain page's rules | Web and mobile equally |
| theme | The token model, accent packs, the theme-to-variables map | Both theme providers |
| i18n | The en and pt translation JSONs | Both i18next inits |
| validation | Zod schemas per form, as translation-aware factories | Every form on both platforms |
| icons | Platform-neutral icon registry, bilingual search, recents | Each app supplies only the renderer |
| contracts | Types generated from the backend's OpenAPI file | The hand-written types are checked against them; CI fails when the copy is behind the backend |
| book-reader | The study notebook's PDF reader: a DOM React component on pdf.js (legacy build) with its page geometry, text layer and outline. No router, store or translations; labels and data come in as props | The web study room, and the phone's reader inside an Expo DOM component |

The backend commits its own `openapi.json`, and one of its tests fails when the file no longer matches the code. The contracts package keeps a copy and generates types from it. CI compares that copy with the backend branch of the same name, or with main when there is none, so a renamed field stops a pull request here before anyone opens the app. The api packages still declare their own types by hand; `contractChecks.ts` checks at compile time that every field of over a hundred of them exists in the generated ones.

## The seams: how sharing actually works

The trick that makes one API layer serve two platforms is a deliberately narrow interface. The api package defines an HttpClient of exactly four methods over a config of exactly three options, so no adapter can silently drop a key. Each app registers its own at boot: the web registers an axios adapter (cookies, silent refresh, interceptors), mobile registers a fetch adapter that adds the `X-Client: mobile` header, keeps the access token in memory, stores the refresh token in the secure store, and does its own single-flight 401 refresh. The same setter-singleton seam repeats for logging and for the agent's SSE stream, where mobile supplies Expo's fetch because React Native's global fetch buffers whole bodies.

What stays per-app is exactly what should: persistence (web uses redux-persist with a PII blacklist; mobile keeps no Redux state across launches and refetches, and only a few device preferences sit in the secure store: list sorts, tutorial progress, and the last theme shown, which the next cold start opens in so it does not paint the default theme until the profile arrives), navigation (react-router vs expo-router's file-based routes), token storage (httpOnly cookie vs secure store), theme application (CSS variables on the document vs NativeWind variables on the root view), and the entire render layer.

## The dual-React tightrope

The web app runs React 18, the mobile app React 19 with React Native, in one npm tree. Root-level overrides pin the mobile versions, Metro pins react and react-native to the mobile app's own node_modules, and a resolver chain redirects three singleton native libraries to the mobile copy, because a hoisted duplicate of the animation runtime silently renders every styled component unstyled. This arrangement works and is tested daily, and it has one commandment written in three separate files: **never run npm dedupe**. Deduping collapses the two Reacts and breaks both bundlers; the documented recovery is a reinstall with prefer-dedupe and a manual check of both React versions.

Two more traps carry warning signs in the repo: Metro's hierarchical lookup must stay enabled (disabling it broke nested Expo transitives), and no test file may live under the mobile app's route directory, because Expo Router turns every file there into a route and the production export fails.

## CI and delivery

One workflow runs the whole graph on every push: typecheck, build, and tests across all workspaces (vitest for web and the packages, jest for mobile), the contracts gate against the backend's file, a brand-asset check, and an npm audit. An e2e job then boots the full stack and runs Playwright against it, with a sibling-branch resolver: when the e2e or backend repo has a branch matching the current one, the job tests against that branch instead of main, so a frontend change that needs new specs can go green before anything merges.

Delivery splits by platform. A push to main deploys the web app to Cloudflare: once every check passes, e2e included, CI runs `wrangler deploy` and the static build goes out as Cloudflare Workers Static Assets (the infrastructure topic covers the hosting). The mobile app has its own workflow, triggered by changes to the mobile app or any shared package, which is the monorepo paying off in CI: a state-package change ships a new Android build. It prebuilds the Android project, builds the signed App Bundle with heavily tuned Gradle flags, and uploads it to the Google Play open testing track, which anyone can join from the store listing and which updates like any other app. Google reviews each release before testers get it. Production and the other tracks go out from the same workflow on a manual run. Each bundle is also kept as a private build artifact, since it's what the Play Console receives and not something anyone installs. Until September 2026 a separate workflow sideloaded an APK through a rolling GitHub release; the Play testing tracks replaced it, internal at first and open testing since October. The app is live on [Google Play](https://play.google.com/store/apps/details?id=com.beyou.mobile). No EAS, no OTA updates yet.
