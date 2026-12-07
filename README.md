[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome#readme)

# 📦 Zero-Dependency NPM Registry

> A curated index of npm packages with **zero dependencies** — lightweight, secure, and self-contained.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Why Zero Dependencies?](#why-zero-dependencies)
- [Key Features](#key-features)
- [SIEVE: Zero-Dependency Proxy](#sieve-zero-dependency-proxy)
- [Zero-Dependency Package Registry](#zero-dependency-package-registry)
- [Getting Started](#getting-started)
- [Registry Format](#registry-format)
- [Updating the Registry](#updating-the-registry)
- [Validation and Handling False Positives](#validation-and-handling-false-positives)
- [Contributing](#contributing)
- [Showcase](#showcase-your-status)
- [License](#license)
- [Code of Conduct](#code-of-conduct)

---

## Project Overview

This repository maintains a curated registry of open-source npm packages (JavaScript & TypeScript) that have **no external dependencies**. This project serves as a valuable resource for developers seeking to build more robust, secure, and performant applications by minimizing supply chain risks and bundle sizes. Packages are primarily identified by the `zero-dependency` topic on GitHub.

The registry is stored as a single, sortable [`registry.json`](./config/registry.json) file.

---

## Why Zero Dependencies?

In today's development landscape, managing dependencies is critical. Packages with zero external dependencies offer significant advantages:

-   🔒 **Minimize Supply Chain Risk:** Eliminates vulnerabilities introduced through transitive dependencies. You know exactly what code is running in your project.
-   🪶 **Keep Bundles Lean:** Crucial for frontend and edge environments where every byte counts. Smaller bundles lead to faster load times and reduced bandwidth usage.
-   🧩 **Stay in Control:** Simplifies auditing, debugging, and understanding your project's codebase.

---

## Key Features

*   **Curated List:** Focuses exclusively on packages with no external dependencies.
*   **Developer-Centric:** Designed to help developers build more secure and efficient applications.
*   **Single JSON Source:** Easy to parse and integrate into build processes or tooling.
*   **Sorted by Popularity:** Registry entries are ordered by GitHub stars, highlighting community favorites.
*   **Automated Updates:** Runs at 6:00UTC on each Monday

---

## SIEVE: Zero-Dependency Proxy

[SIEVE](https://github.com/moshmodo/sieve) is a local proxy that intercepts npm installs and limits them to libraries with zero dependencies. It helps you minimize transitives and reduce supply chain risk while keeping your bundle sizes lean.

- **Launch:** Run `npx sieve` in your terminal. It will listen to npm commands and help you evaluate or block libraries based on their dependency chain.

### Ensuring Compatibility

Our registry table uses a ✅ or ⛔ icon to indicate if an application is provided as a public npm library. For SIEVE to associate your repository correctly with its npm package, please add the following block to your `package.json`:

```json
  "repository": {
    "type": "git",
    "url": "git+https://github.com/<handle>/<repository>"
  }
```

This ensures a direct link between the npm registry and your GitHub source.

---

## Zero-Dependency Package Registry
 
This section lists the curated zero-dependency npm packages. The list is generated automatically and sorted by popularity (minimum 5 GitHub stars).

<!-- REGISTRY_TABLE_START -->

### Heavy Hitters

| Name | Full Name | Description | ⭐ | npmjs.com |
|------|-----------|-------------|------|------:|
| [charts](https://github.com/frappe/charts) | frappe/charts | Simple, responsive, modern SVG Charts with zero dependencies | 15,109 | ✅ |
| [wouter](https://github.com/molefrog/wouter) | molefrog/wouter | 🥢 A minimalist-friendly ~2.2KB routing for React and Preact | 7,921 | ✅ |
| [tweakpane](https://github.com/cocopon/tweakpane) | cocopon/tweakpane | :control_knobs: Compact GUI for fine-tuning parameters and monitoring value changes | 4,851 | ✅ |
| [jslint](https://github.com/jslint-org/jslint) | jslint-org/jslint | JSLint, The JavaScript Code Quality and Coverage Tool | 3,657 | ✅ |
| [dockview](https://github.com/dockview/dockview) | dockview/dockview | Zero dependency docking layout manager supporting tabs, groups, grids and splitviews. Supports React, Vue, Angular, and vanilla TypeScript. | 3,580 | ✅ |
| [react-colorful](https://github.com/omgovich/react-colorful) | omgovich/react-colorful | 🎨 A tiny (3,1 KB) color picker component for React and Preact apps | 3,571 | ✅ |
| [hucre](https://github.com/productdevbook/hucre) | productdevbook/hucre | Zero-dependency spreadsheet engine. Read & write XLSX, CSV, ODS. Pure TypeScript, works everywhere. | 2,285 | ✅ |
| [colord](https://github.com/omgovich/colord) | omgovich/colord | 👑 A tiny yet powerful JavaScript library for high-performance color manipulations and conversions | 1,910 | ✅ |
| [picocolors](https://github.com/alexeyraspopov/picocolors) | alexeyraspopov/picocolors | The tiniest and the fastest library for terminal output formatting with ANSI colors | 1,760 | ✅ |
| [fireworks-js](https://github.com/crashmax-dev/fireworks-js) | crashmax-dev/fireworks-js | 🎆 A simple fireworks library! Ready to use components available for React, Vue 3, Svelte, Angular, Preact, Solid, and Web Components. | 1,386 | ✅ |
| [poku](https://github.com/wellwelwel/poku) | wellwelwel/poku | 🐷 Poku makes testing easy for Node.js, Bun, Deno, and you at the same time. | 1,181 | ✅ |

### Rising Stars

| Name | Full Name | Description | ⭐ | npmjs.com |
|------|-----------|-------------|------|------:|
| [ding](https://github.com/YusufCeng1z/ding) | YusufCeng1z/ding | Toasts with real spring physics. One toast that morphs in place. No dependencies. React, Svelte, Vue and plain DOM. | 909 | ✅ |
| [giant](https://github.com/heapwolf/giant) | heapwolf/giant | A Component Framework with SSR for Rust & Nodejs. Inspired by React, Tailwind, ShadCN, & Next.js | 886 | ⛔ |
| [cloudflare-worker-jwt](https://github.com/tsndr/cloudflare-worker-jwt) | tsndr/cloudflare-worker-jwt | A lightweight JWT implementation with ZERO dependencies for Cloudflare Workers. | 875 | ✅ |
| [FableCut](https://github.com/ronak-create/FableCut) | ronak-create/FableCut | Zero-dependency browser video editor that AI agents can drive — JSON timeline, MCP + REST, live-reloading UI | 847 | ✅ |
| [financial](https://github.com/lmammino/financial) | lmammino/financial | A Zero-dependency TypeScript/JavaScript financial library (based on numpy-financial) for Node.js, Deno and the browser | 727 | ✅ |
| [arcsecond](https://github.com/francisrstokes/arcsecond) | francisrstokes/arcsecond | ✨Zero Dependency Parser Combinator Library for JS Based on Haskell's Parsec | 579 | ⛔ |
| [etiket](https://github.com/productdevbook/etiket) | productdevbook/etiket | Zero-dependency barcode & QR code SVG, PNG generator. 40+ formats, styled QR codes, tree-shakeable. Pure TypeScript. | 498 | ✅ |
| [setup-gateway](https://github.com/Sinholms/setup-gateway) | Sinholms/setup-gateway | Konfigurator gateway OpenAI-compatible untuk Claude Code, OpenCode, dan Codex CLI. Zero-dependency, interaktif + CI, backup atomik + restore, config preservation, selftest built-in. | 444 | ⛔ |
| [vibex](https://github.com/Raja0sama/vibex) | Raja0sama/vibex | Architecture diagrams and checkable docs from your codebase — ERD, C4, API and lifecycle — generated from Prisma, OpenAPI or GraphQL. One HTML file, no server. | 365 | ✅ |
| [unemail](https://github.com/productdevbook/unemail) | productdevbook/unemail | One unified email API across 18 providers (SMTP, Resend, SES, Postmark, SendGrid, Mailgun, …). Zero deps, RFC 8058 + DKIM ready, edge-first, strict TypeScript. | 297 | ✅ |
| [vanilla-back-to-top](https://github.com/vfeskov/vanilla-back-to-top) | vfeskov/vanilla-back-to-top | Simple and smooth Back To Top button | 268 | ✅ |
| [bar-of-progress](https://github.com/badrap/bar-of-progress) | badrap/bar-of-progress | A small, easy & zero-dependency progress bar component | 248 | ✅ |
| [claude-pulse](https://github.com/nikitadoudikov/claude-pulse) | nikitadoudikov/claude-pulse | Local, zero-dependency dashboard for Claude Code: live token usage and context, lost-session recovery, full-text search, and approve tool calls from your phone. | 247 | ⛔ |
| [staticshield](https://github.com/wangshengithub/staticshield) | wangshengithub/staticshield | 一款安全又便捷的网页加密工具。采用 AES-256 + PBKDF2 百万次迭代 + HMAC 验签，密码与解密全程留在浏览器本地；一条命令或图形界面即可把 HTML（乃至整站 css/js/图片）加密成自解密页面，部署到任意静态托管。Secure, effortless HTML encryption: AES-256, PBKDF2 (1M iterations), HMAC, with fully client-side decryption. Encrypt an entire site (CSS/JS/images) into a self-decrypting file via one command or GUI—deploy anywhere static. | 245 | ⛔ |
| [engramory](https://github.com/tinqiao-oss/engramory) | tinqiao-oss/engramory | Agent 通用长期记忆层：Agent 将重要信���按类型记录为多篇可读的 markdown 记忆文档，文档以链接形式列在限长索引中，索引随会话自动注入。DeepSeek Harness（dsh）有专用插件 dsh-engramory。 | 217 | ✅ |
| [pure-http](https://github.com/htdangkhoa/pure-http) | htdangkhoa/pure-http | ✨ The simple web framework for Node.js with zero dependencies. | 214 | ✅ |
| [consent-banner-js](https://github.com/tagconcierge/consent-banner-js) | tagconcierge/consent-banner-js | A zero-dependency, lightweight (~3kB), consent platform agnostic, cookie banner for any website (compatible with Google Consent Mode). | 199 | ⛔ |
| [super-utils-plus](https://github.com/Dhaxor/super-utils-plus) | Dhaxor/super-utils-plus | Modern typed utility library in the spirit of Lodash — 140+ array/object/string/function helpers with zero dependencies (ESM + CJS) | 195 | ✅ |
| [dataclass](https://github.com/alexeyraspopov/dataclass) | alexeyraspopov/dataclass | Data classes for TypeScript & JavaScript | 190 | ✅ |
| [bonsai-js](https://github.com/danfry1/bonsai-js) | danfry1/bonsai-js | A safe, zero-dependency expression language for rules, filters, and templates | 187 | ✅ |
| [kiara-ts](https://github.com/kapoorlabs/kiara-ts) | kapoorlabs/kiara-ts | In-memory search for TypeScript: query any combination of fields without an index per combination, with typo correction and type-ahead. No runtime dependencies; runs in browsers, Web Workers, and Node.js. | 185 | ✅ |
| [zen-proxy](https://github.com/12errh/zen-proxy) | 12errh/zen-proxy | Use OpenCode Zen's free models in any coding agent. OpenAI + Anthropic compatible, so Claude Code works too. No account, no API key. | 152 | ⛔ |
| [h5wasm](https://github.com/usnistgov/h5wasm) | usnistgov/h5wasm | A WebAssembly HDF5 reader/writer library  | 151 | ✅ |
| [react-apple-signin-auth](https://github.com/a-tokyo/react-apple-signin-auth) | a-tokyo/react-apple-signin-auth |  Apple signin for React using the official Apple JS SDK | 139 | ✅ |
| [llm](https://github.com/ultralytics/llm) | ultralytics/llm | Zero-dependency JavaScript AI chat widget with SSE streaming, search, page context, accessibility, and theming. | 131 | ⛔ |
| [sumak](https://github.com/productdevbook/sumak) | productdevbook/sumak | Type-safe SQL query builder. Zero dependencies, AST-first, hookable, tree-shakeable. Pure TypeScript. | 127 | ✅ |
| [cizgile](https://github.com/productdevbook/cizgile) | productdevbook/cizgile | cizgile — Zero-dependency URL slug engine. RFC 3986/3987 slugs, transliteration for 7 scripts, Unicode slugs, IRI ↔ URI, percent-encoding. Pure TypeScript, works everywhere. | 122 | ✅ |
| [twallpaper](https://github.com/crashmax-dev/twallpaper) | crashmax-dev/twallpaper | 🌈 Multicolor gradient wallpaper created algorithmically and shimmers smoothly. | 121 | ✅ |
| [ruanzhu-kit](https://github.com/CatCatUncle/ruanzhu-kit) | CatCatUncle/ruanzhu-kit | 中国软著登记材料生成器：源码进去，页数一页不差的 PDF 出来 | 120 | ⛔ |
| [humanizer-lint](https://github.com/yanstd888/humanizer-lint) | yanstd888/humanizer-lint | A local, zero-dependency prose, copywriting, UI-text, and code-comment linter that flags stiff, AI-sounding writing (stock phrases, flat sentence rhythm, repeated wording) and tells you what to revise. Includes 8 language packs. A style checker, not an AI detector. | 118 | ✅ |

### The Wildcards

| Name | Full Name | Description | ⭐ | npmjs.com |
|------|-----------|-------------|------|------:|
| [rolecraft](https://github.com/rolecraft-sh/rolecraft) | rolecraft-sh/rolecraft | The security-first skill manager for AI agents — every install runs a security scan. Manage skills & MCP servers across 90 agents. Zero-dependency CLI. | 99 | ✅ |
| [float-labels.js](https://github.com/pryley/float-labels.js) | pryley/float-labels.js | A zero-dependency plugin that applies the float label pattern to a form. | 88 | ✅ |
| [Perspective](https://github.com/Leopoldthecoder/Perspective) | Leopoldthecoder/Perspective | 🖼Parallax scrolling effect. And more. | 84 | ⛔ |
| [zero-crash](https://github.com/AbhishekSuresh2/zero-crash) | AbhishekSuresh2/zero-crash | 🛡️ Zero-dependency runtime crash guard for Node.js apps with disciplined exits and clean logs | 82 | ✅ |
| [meeko](https://github.com/kongnet/meeko) | kongnet/meeko | zero-dependency Nodejs Personal  awesome utilities | 81 | ✅ |
| [html-visual-editor](https://github.com/matongAI-lab/html-visual-editor) | matongAI-lab/html-visual-editor | 帮助非程序员把 AI 生成的 HTML 改到能用 \| A browser-based visual touch-up tool for AI-generated static HTML. No install — just double-click index.html. | 80 | ⛔ |
| [portakal](https://github.com/productdevbook/portakal) | productdevbook/portakal | Universal printer language SDK — 9 languages, 9 parsers, 63 cross-compilers. TSC, ZPL, EPL, ESC/POS, CPCL, DPL, SBPL, Star PRNT, IPL. Zero dependencies. Pure TypeScript. | 78 | ✅ |
| [binding-of-isaac-webgame](https://github.com/liyupi/binding-of-isaac-webgame) | liyupi/binding-of-isaac-webgame | 《以撒的结合》风格的俯视角肉鸽地牢网页游戏：12 层地牢 / 13 个 Boss / 55 件道具，零依赖零构建，全部美术由 Canvas 2D 代码绘制 | 77 | ⛔ |
| [node-bring-api](https://github.com/foxriver76/node-bring-api) | foxriver76/node-bring-api | Node module to mange Bring! shopping lists | 75 | ✅ |
| [pwa-install](https://github.com/ProgressiveWebComponents/pwa-install) | ProgressiveWebComponents/pwa-install | A tiny vanilla (zero-dependency) non-visual native browser web component (plug-n-play custom HTML element and extensible class) that helps implement custom patterns for promoting progressive web apps (PWA) installation | 74 | ⛔ |
| [plandeck](https://github.com/OthmanAdi/plandeck) | OthmanAdi/plandeck | The visual Kanban for long-running AI agents. Watch your agent's plan organize itself: dependencies unlock into Ready, the critical path lights up, the one next move is obvious. Nobody wants to read a markdown plan. | 69 | ✅ |
| [cubicle](https://github.com/caglarutkuguler/cubicle) | caglarutkuguler/cubicle | Cubicle: a live pixel-art office for your AI agents (Paperclip, Claude Code, Codex, Gemini CLI). See who works, who needs you, who failed; KPI board, Telegram alerts, HD themes. Zero dependencies, read-only. | 64 | ✅ |
| [terlik.js](https://github.com/badursun/terlik.js) | badursun/terlik.js | Ultra-fast multi-language profanity filter, designed Turkish-first and extensible to any language. Catches leet speak, agglutination & evasion patterns. Zero deps, TypeScript, 35 KB. | 64 | ✅ |
| [lru.min](https://github.com/wellwelwel/lru.min) | wellwelwel/lru.min | 🔥 An extremely fast and efficient LRU cache for JavaScript with high compatibility (including Browsers). | 62 | ✅ |
| [ws](https://github.com/rabbxdev/ws) | rabbxdev/ws | Zero-copy WebSocket for every runtime. One import. 4KB. No native deps. | 61 | ⛔ |
| [get-ssl-certificate](https://github.com/johncrisostomo/get-ssl-certificate) | johncrisostomo/get-ssl-certificate | A zero-dependency utility that returns a website's SSL certificate | 60 | ✅ |
| [prpl](https://github.com/tyhopp/prpl) | tyhopp/prpl | Lightweight static site generator | 60 | ⛔ |
| [niimbot-web-bluetooth](https://github.com/iscarelli/niimbot-web-bluetooth) | iscarelli/niimbot-web-bluetooth | Zero-dependency Web Bluetooth driver + reverse-engineered protocol docs to print Niimbot label printers straight from the browser — no app. Validated on B1, B1 Pro, B2 Pro, M2-H, D11_H, D110 and N1. | 59 | ✅ |
| [ziwei-star-chart](https://github.com/git-mark123/ziwei-star-chart) | git-mark123/ziwei-star-chart | 开源紫微斗数排盘工具 · 星轨云海主题 · 零依赖纯前端 \| 木雁山人 | 58 | ⛔ |
| [lite-fifo](https://github.com/kleinron/lite-fifo) | kleinron/lite-fifo | Lightweight and efficient implementations of FIFO/Queue, written in pure javascript | 56 | ✅ |
| [flare-redact](https://github.com/flare-collection/flare-redact) | flare-collection/flare-redact | Keep secrets and PII out of logs, Sentry, LLM prompts and commits. Reads values, not field names. Zero dependencies. | 56 | ✅ |
| [contro](https://github.com/niklashigi/contro) | niklashigi/contro | :video_game: Game controls done right. | 51 | ⛔ |
| [srpc](https://github.com/yzITI/srpc) | yzITI/srpc | Simplest Server-Client Communication for both JavaScript and Python! | 50 | ⛔ |
| [skill_manager](https://github.com/ssssssanjiu/skill_manager) | ssssssanjiu/skill_manager | A local web panel for managing Claude Code skills — paste a GitHub URL to install, symlink-hosted with zero copies, plus a daily feed of newly published skills. Zero dependencies. | 50 | ⛔ |
| [dsh-knit](https://github.com/PolinniZhong/dsh-knit) | PolinniZhong/dsh-knit | 面向 AI Coding Agent 的任务感知工作区上下文检索与生命周期追踪：按当前任务找到、组织并持续追踪最相关的文档、代码与媒体。纯本地、零模型调用、零网络。  Task-aware workspace context retrieval and lifecycle tracking for AI coding agents. Find, organize, and track the workspace context most relevant to the task at hand — locally, deterministically, zero model calls, zero network. | 49 | ✅ |
| [hydrate-text](https://github.com/vasilii-kovalev/hydrate-text) | vasilii-kovalev/hydrate-text | A small, dependency-free and strongly typed template engine. | 48 | ✅ |
| [parse-nested-form-data](https://github.com/milamer/parse-nested-form-data) | milamer/parse-nested-form-data | Tiny (under 2 kB), dependency-free parser that turns FormData into nested objects and arrays, based on the field names. Works in browsers, Node.js, Deno, Bun and edge runtimes. | 48 | ✅ |
| [md-lite-js](https://github.com/croct-tech/md-lite-js) | croct-tech/md-lite-js | 📝 A simple and easy-to-use Markdown parser and render for basic formatting. &lt; 5 KB gzipped! | 48 | ✅ |
| [jsonhilo](https://github.com/xtao-org/jsonhilo) | xtao-org/jsonhilo | Fast lossless JSON parse event streaming, in JavaScript. | 45 | ✅ |
| [headless-combobox](https://github.com/crvouga/headless-combobox) | crvouga/headless-combobox | ⚡️Zero dependencies 🔌 Framework agnostic 💪 TypeScript 🧠 Headless Combobox | 45 | ✅ |
| [lobsterjs](https://github.com/Hacknock/lobsterjs) | Hacknock/lobsterjs | A tool to convert Markdown into simple and rich web pages. | 43 | ✅ |
| [ahize](https://github.com/productdevbook/ahize) | productdevbook/ahize | One unified API for 18 live-chat & customer-support widgets. Zero deps, tree-shakeable, SSR-safe, CSP-aware, strict TypeScript. | 43 | ✅ |
| [officeace2api](https://github.com/Q-shuang-dot/officeace2api) | Q-shuang-dot/officeace2api | Turn a model gateway into a standard OpenAI-compatible API with a built-in web console. Zero deps (Node.js built-ins only). 把华为云果办 OfficeAce 模型网关反代成标准 OpenAI 兼容 API，自带中文控制台。 | 43 | ⛔ |
| [microgpt-ts](https://github.com/dubzdubz/microgpt-ts) | dubzdubz/microgpt-ts | A complete GPT built from scratch in TypeScript with zero dependencies | 43 | ⛔ |
| [PureJsImage](https://github.com/a-r-d/PureJsImage) | a-r-d/PureJsImage | Low-memory, zero-dependency image codecs and processing in pure TypeScript for Node.js, browsers, and serverless runtimes. Bounded decode/resize pipelines plus deep TIFF, scientific raster, GeoTIFF, OME-TIFF, and whole-slide support. | 42 | ✅ |
| [lattice](https://github.com/plausibleventures/lattice) | plausibleventures/lattice | Isometric games made easy — an agentic game kit. 12 agent skills over 9 zero-dependency TypeScript packages. Type one sentence, get a playable game. | 41 | ⛔ |
| [weread-mp-fetcher](https://github.com/Pengyf04/weread-mp-fetcher) | Pengyf04/weread-mp-fetcher | 通过微信读书抓取公众号最新文章。零依赖，复用你已登录的 Chrome，输出 mp.weixin 原文直链。 | 40 | ⛔ |
| [Opaline](https://github.com/Inlaylab/Opaline) | Inlaylab/Opaline | Give every user a face. Seeded, deterministic SVG avatars for React, Vue, Angular, Svelte & Web Components. Zero deps, SSR-safe, MIT. | 38 | ✅ |
| [biggest](https://github.com/hmmhmmhm/biggest) | hmmhmmhm/biggest | (TS) Tiny 2kb, zero deps, infinite precision: Biggest for all your big integer + big decimal needs. | 37 | ⛔ |
| [merchantid](https://github.com/alhifnywahid/merchantid) | alhifnywahid/merchantid | Unofficial zero-dependency TypeScript toolkit for Indonesian merchants: turns a static QRIS into unique per-order dynamic QRIS and reconciles settlement from GoPay (GoBiz) and ShopeePay merchant transaction feeds. | 37 | ✅ |
| [terrario](https://github.com/terrario-js/terrario) | terrario-js/terrario | A refined, expressive parser combinator library. | 35 | ⛔ |
| [detector-js](https://github.com/pixu1980/detector-js) | pixu1980/detector-js | DetectorJS, zero-dependency platform/environment detector written in ES6 | 34 | ✅ |
| [tapzero](https://github.com/socketsupply/tapzero) | socketsupply/tapzero | Zero dependency test framework | 34 | ✅ |
| [dsh-toolkit](https://github.com/omdsh-dev/dsh-toolkit) | omdsh-dev/dsh-toolkit | DSH 零���赖工具包 collection —— time / encoding / json / calculator / csv / regex / markdown / diff / stat / schema 十个确定性工具，统一入口一键安装 | 33 | ⛔ |
| [ARE](https://github.com/BeratARPA/ARE) | BeratARPA/ARE | A lightweight, zero-dependency Action-Rule-Event engine for .NET (C#, Unity) and JavaScript/TypeScript. Build complex logic pipelines with a fluent API. | 32 | ⛔ |
| [simple-liquid-glass](https://github.com/lucaperullo/simple-liquid-glass) | lucaperullo/simple-liquid-glass | The only zero-dependency liquid glass component with real refraction on iPhone & Safari — not a blur fallback. React 16.8–19 + web-component. ~6.5KB. | 31 | ✅ |
| [rapier-jxl](https://github.com/jackskip22/rapier-jxl) | jackskip22/rapier-jxl | JPEG XL in WebAssembly + JS with optional WebGPU & parallel workers. Brotli: ~60 KB exact capture, ~350 KB complete capture, ~350 KB upload, ~500 KB full Rapier image encoder. HDR, metadata, lossless JPEG, video/GIF to animation, resumable edge encode, serve, polyfill, decode. Auto quality. CLI & npx jpegxl add: 22 platforms. No dependencies. MIT. | 31 | ✅ |
| [tyrell](https://github.com/gersak/tyrell) | gersak/tyrell | Clojurescript WebComponents library | 31 | ✅ |
| [penote](https://github.com/burakboduroglu/penote) | burakboduroglu/penote | Agentic learning docs: programming notes that agents and people can both read, search and open. Plain Markdown with a zero-dependency CLI and web UI. | 30 | ✅ |
| [leseq](https://github.com/ugaya40/leseq) | ugaya40/leseq | Lazy collection(lazy list) with high tree-shaking affinity and easy customization. | 29 | ✅ |
| [WebWebWeb](https://github.com/instafluff/WebWebWeb) | instafluff/WebWebWeb | The zero-dependency alternative to ExpressJS. Create web servers with APIs SUPER EASILY in just a few lines of code. | 28 | ✅ |
| [wsl-command](https://github.com/kongaiyi917-source/wsl-command) | kongaiyi917-source/wsl-command | An ultra-lightweight, zero-dependency local project dashboard & process orchestration console for WSL2 / Windows. | 28 | ⛔ |
| [grow-loop](https://github.com/Trunks820/grow-loop) | Trunks820/grow-loop | 让方案长成交付：面向 AI 编程 Agent 的零依赖多包交付状态机（2+2+2 自动升级与刹车、跨宿主接力、零凭据托管、脱敏证据包）。 | 27 | ⛔ |
| [seslen](https://github.com/productdevbook/seslen) | productdevbook/seslen | Zero-dep, tree-shakeable Web Audio library with synthesised UI presets, buses + ducking, polyphony cap, throttle, jitter, fades, pan, sprites, OfflineAudioContext render-to-WAV, AnalyserNode tap, prefers-reduced-motion + SSR-safe. Strict TypeScript. | 27 | ✅ |
| [connector-sdk](https://github.com/oomol-lab/connector-sdk) | oomol-lab/connector-sdk | Thin, zero-dependency TypeScript client for the OOMOL Connector gateway — call any connector action, proxy upstream APIs, and introspect the catalog. | 27 | ✅ |
| [lingo](https://github.com/pascalorg/lingo) | pascalorg/lingo | Make forms easier, LLM tools safer. Natural-language quantities, units, dates & ranges parsed into canonical values — zero dependencies, two-way. | 27 | ✅ |
| [srvs](https://github.com/okwolf/srvs) | okwolf/srvs | zero dependency dev server | 26 | ✅ |
| [AB-Audio-Player](https://github.com/mattbartley/AB-Audio-Player) | mattbartley/AB-Audio-Player | HTML, CSS, JS only A/B audio player. Toggle and compare two versions of the same audio. | 26 | ⛔ |
| [JevLoop](https://github.com/zjunlp/JevLoop) | zjunlp/JevLoop | Acta: A Decision-Centric Runtime for Agents | 26 | ⛔ |
| [flowdown](https://github.com/localixai/flowdown) | localixai/flowdown | Ultrafast, lightweight streaming Markdown for React and AI replies | 26 | ✅ |
| [yay-machine](https://github.com/maurice/yay-machine) | maurice/yay-machine | The State Machine with more YAY! | 25 | ✅ |
| [NanoJSON](https://github.com/pardnchiu/NanoJSON) | pardnchiu/NanoJSON | (package) A zero-dependency vanilla JavaScript visual JSON editor with tree editing, per-node type switching, and lifecycle hooks | 25 | ✅ |
| [Physics-Toast](https://github.com/vorojar/Physics-Toast) | vorojar/Physics-Toast | Toast notifications with real spring physics & Dynamic Island morphing — a zero-dependency alternative to Sonner. Pure vanilla JS, ~20KB, no React/framework needed. Damped spring engine, SVG gooey effects, 6 toast types. 弹簧物理 Toast 通知，零依赖，Sonner 的原生 JS 平替。 | 25 | ⛔ |
| [temporal-parser](https://github.com/taskade/temporal-parser) | taskade/temporal-parser | A lexer and parser for ISO 8601, RFC 3339, and IXDTF temporal expressions, built with compiler design principles. | 25 | ✅ |
| [picto-qr](https://github.com/nejcar20/picto-qr) | nejcar20/picto-qr | QR codes where the picture is the code: drawn by the code's own squares, checked by a real decoder. Zero-dependency JS, runs in Node and the browser. | 25 | ⛔ |
| [palletface](https://github.com/puri-adityakumar/palletface) | puri-adityakumar/palletface | Avatar generator for profile pictures in pixel art, dithered, and geometric styles. The same seed and options produce the same SVG. | 24 | ✅ |
| [zen-proxy](https://github.com/Parithosh-Varma/zen-proxy) | Parithosh-Varma/zen-proxy | zen-proxy is a local translation proxy that bridges Claude Code's Anthropic Messages API with OpenCode Zen's OpenAI‑compatible Chat Completions endpoint (https://opencode.ai/zen/v1). It forwards requests so you can use Zen's free model tier — hy3-free, deepseek-v4-flash-free, nemotron-3-ultra-free, and others — directly from Claude Code, with full  | 24 | ⛔ |
| [react-headless-carousel](https://github.com/daformat/react-headless-carousel) | daformat/react-headless-carousel | A react headless carousel component with zero-dependency: scrollable, and swipeable carousel, even on desktop, complete with snapping, friction, rubber-banding and overscroll. | 24 | ✅ |
| [unblind](https://github.com/Santazuki/unblind) | Santazuki/unblind | A vision backend for AI Agents — self-healing Claude Code Agent Skill. Routes images to Mimo/OpenAI/Ollama vision API. | 24 | ⛔ |
| [doxor.js](https://github.com/mojtaba-afraz/doxor.js) | mojtaba-afraz/doxor.js | Lightweight IndexedDB wrapper for the browser  | 23 | ✅ |
| [skalex](https://github.com/TarekRaafat/skalex) | TarekRaafat/skalex | AI-first, zero-dependency JavaScript database. Vector search, agent memory, MCP server, and encryption built in. Node.js, Bun, Deno, browsers, and edge runtimes. | 22 | ✅ |
| [filter-ast](https://github.com/Zagorodnyi/filter-ast) | Zagorodnyi/filter-ast | Parses a declarative filter object with $op(value) strings into a typed, database-agnostic filter AST. Zero dependencies, ~50 ns per call. | 22 | ⛔ |
| [job-ripper](https://github.com/dshovchko/job-ripper) | dshovchko/job-ripper | Rips through CPU-heavy file jobs on all cores via worker_threads. Zero deps, zero config. CLI + API | 22 | ✅ |
| [xls-reader](https://github.com/zanlucathiago/xls-reader) | zanlucathiago/xls-reader | Zero-dependency reader for legacy .xls (BIFF8 / Excel 97–2003) files. Returns each sheet as a grid of typed cells. Runs in Node and the browser. | 22 | ✅ |
| [react-swipeable-cards](https://github.com/daformat/react-swipeable-cards) | daformat/react-swipeable-cards | A react headless swipeable cards carousel with zero-dependency, discard or send to back of the stack (without any clipping), looping or not. | 22 | ✅ |
| [image-palette-webgpu](https://github.com/IvanLudvig/image-palette-webgpu) | IvanLudvig/image-palette-webgpu | A tiny zero-dependency browser package that extracts dominant color or color palette from an image using WebGPU API with various algorithms | 21 | ⛔ |
| [myslt-alerts](https://github.com/ri7in/myslt-alerts) | ri7in/myslt-alerts | Get alerted on WhatsApp as your Sri Lanka Telecom broadband quota drains. Zero dependencies, runs free on GitHub Actions. Includes an unofficial reference for the MySLT API. | 21 | ⛔ |
| [env-smart](https://github.com/jessety/env-smart) | jessety/env-smart | Zero-dependency Node library for using .env files with default values and types in TS/JS | 20 | ✅ |
| [springtype](https://github.com/springtype-org/springtype) | springtype-org/springtype | ~1k TypeScript/TSX nano-framework for the web | 20 | ✅ |
| [z-data](https://github.com/funlang/z-data) | funlang/z-data | Z-data is an extremely lightweight zero configuration embedded mini front-end js framework. | 20 | ⛔ |
| [quikdown](https://github.com/deftio/quikdown) | deftio/quikdown | Fast, secure markdown parser with bidirectional HTML conversion, plugin system, and live editor.    Zero dependencies, XSS-safe by default.  ~18KB core / ~125KB editor. | 19 | ✅ |
| [ohnejs](https://github.com/ohnejs/ohnejs) | ohnejs/ohnejs | A zero-dependency TypeScript framework for the web. | 19 | ✅ |
| [flexily](https://github.com/beorn/flexily) | beorn/flexily | Pure JavaScript flexbox layout engine — Yoga-compatible API, 2.5x faster initial layout, 5.5x faster re-layout, zero WASM | 19 | ✅ |
| [titef](https://github.com/shikaan/titef) | shikaan/titef | 🌠 A tiny, lightning-fast, zero-dependecies JavaScript test framework 🌠 | 18 | ✅ |
| [pool-anything](https://github.com/Parithosh-Varma/pool-anything) | Parithosh-Varma/pool-anything | Pool free-tier API keys from any provider and rotate through them — round-robin key selection, per-key usage/quota tracking, and a drop-in HTTP proxy with a built-in web UI. TypeScript + SQLite, zero runtime dependencies. | 18 | ✅ |
| [hyperfrontend](https://github.com/AndrewRedican/hyperfrontend) | AndrewRedican/hyperfrontend | MIT-licensed microfrontend runtime solution | 18 | ✅ |
| [gm-compat](https://github.com/chocolateboy/gm-compat) | chocolateboy/gm-compat | Portable monkey-patching for userscripts | 17 | ⛔ |
| [unmarkk](https://github.com/Dhirenderchoudhary/unmarkk) | Dhirenderchoudhary/unmarkk | Privacy-first watermark and metadata remover. Strips identifying metadata, AI provenance manifests, and invisible Unicode carriers from your files entirely locally with zero dependencies. | 17 | ✅ |
| [nasa](https://github.com/glhfuck/nasa) | glhfuck/nasa | Typed dynamic configuration & feature flags for Go (Postgres/SQLite) with built-in Web UI and zero dependencies. | 17 | ⛔ |
| [maximus](https://github.com/helderberto/maximus) | helderberto/maximus | ⚔️ The typed helpers every Node and React project rewrites: typed URLs, retry, debounce, storage and React hooks. Zero dependencies, ESM. | 16 | ✅ |
| [srcset-parse](https://github.com/molefrog/srcset-parse) | molefrog/srcset-parse | 🏙  Extra tiny `srcset` attribute parser ~150B | 16 | ⛔ |
| [zero-dependency](https://github.com/zero-dependency/zero-dependency) | zero-dependency/zero-dependency | 📦 Zero Dependency monorepository | 16 | ⛔ |
| [agent-hub](https://github.com/ichikuruma22-star/agent-hub) | ichikuruma22-star/agent-hub | One private room for all your AI tools — self-starting Desktop app, Auto-Wake @mentions, 1-click setup for 35 apps incl. Hermes, Git diff/PR, 29 MCP tools, Rust Tauri v2. | 16 | ⛔ |
| [uri](https://github.com/coroboros/uri) | coroboros/uri | RFC-3986 URI toolkit for Node.js. IDN (RFC-3987), IPv6 zone identifiers (RFC 6874), Sitemap protocol. Zero dependencies. | 15 | ✅ |
| [tiny-jest](https://github.com/ValeriaVG/tiny-jest) | ValeriaVG/tiny-jest | Minimalistic zero dependency Jest-like test library to run tests in browser, nodejs or deno | 15 | ⛔ |
| [virtual-gamepad-lib](https://github.com/KW-M/virtual-gamepad-lib) | KW-M/virtual-gamepad-lib | Display & emulate interactive gamepads in the browser using the native gamepad api. Modular with zero dependencies. | 15 | ✅ |
| [csv-pipe](https://github.com/martsinlabs/csv-pipe) | martsinlabs/csv-pipe | Typed, zero-dependency CSV parser and encoder for TypeScript. Streams with flat memory and runs on Node, browsers, Deno, Bun, and edge. | 15 | ✅ |
| [react-instastories](https://github.com/kenclaron/react-instastories) | kenclaron/react-instastories | The modern lightweight zero-dependency UI library for instastories feature. Try the React Stories Library on the production page. | 15 | ✅ |
| [lilac](https://github.com/maifeeulasad/lilac) | maifeeulasad/lilac | lilac: A smooth, modern WYSIWYG text editor built with TypeScript. Framework-agnostic core with adapters for React, Preact, Vue, Svelte, Solid, Angular, Lit, Qwik, Alpine.js, Ember, Astro, and Vanilla JS. | 15 | ✅ |
| [lightsquare](https://github.com/kibitzo/lightsquare) | kibitzo/lightsquare | A chessboard for the web that stays smooth on every phone. MIT. | 15 | ✅ |
| [agent-loop-guard](https://github.com/OMD-123/agent-loop-guard) | OMD-123/agent-loop-guard | Zero-dependency guardrail framework for AI agents. Stops runaway loops, prompt injection, hallucination and unsafe tool calls before they execute. Provider-agnostic, dual ESM/CJS, TypeScript-first. | 15 | ✅ |
| [MermZen](https://github.com/caoergou/MermZen) | caoergou/MermZen | A clean, lightweight Mermaid diagram editor — hand-drawn style, live preview, and one-click export. | 15 | ⛔ |
| [tinyDrawer.js](https://github.com/jenstornell/tinyDrawer.js) | jenstornell/tinyDrawer.js | Really small mobile menu navigation sliding in from the left | 14 | ⛔ |
| [naming-conventions-modeler](https://github.com/vhidvz/naming-conventions-modeler) | vhidvz/naming-conventions-modeler | Simple and Fast naming conventions modeler implemented by Proxy, zero dependencies. | 14 | ✅ |
| [jsonc.min](https://github.com/wellwelwel/jsonc.min) | wellwelwel/jsonc.min | ✨ Faster and safer JSON and JSONC minify, parse and stringify for JavaScript (Browser compatible) — 2.3KB. | 14 | ✅ |
| [FsBrowserSide](https://github.com/WaRtr0/FsBrowserSide) | WaRtr0/FsBrowserSide | FS Browser side Javascript module (server-to-client adaptation) | 14 | ✅ |
| [dsh-pet-whale](https://github.com/nzl153/dsh-pet-whale) | nzl153/dsh-pet-whale | 桌宠小鲸鱼：DSH（DeepSeek Harness）桌宠插件，桌面端和网页端都能用，随 agent 状态切换动画，纯 DOM 零依赖 | 14 | ✅ |
| [asterisk-ami-node](https://github.com/ictinnovations/asterisk-ami-node) | ictinnovations/asterisk-ami-node | Dependency-free Asterisk Manager Interface (AMI) client for Node.js. TypeScript, event streaming, auto-reconnect, ESM + CommonJS. | 14 | ✅ |
| [zpi-sdk](https://github.com/zeative/zpi-sdk) | zeative/zpi-sdk | Universal zero-dependency TypeScript SDK for the Zapi (Zest API) scraper platform | 14 | ✅ |
| [penciled](https://github.com/himanshu13ps/penciled) | himanshu13ps/penciled | Technical diagrams, sketched in pencil. An agent skill and CLI that turns JSON into hand-drawn architecture diagrams. No dependencies. | 14 | ⛔ |
| [antigravity-hub](https://github.com/Horikita-9-Suzune-Max-Ultrafast/antigravity-hub) | Horikita-9-Suzune-Max-Ultrafast/antigravity-hub | 专为 Google Antigravity 打造的模块化零依赖原生控制中心（MCP App）：集上下文监控与累计用量统计、本地代码审查、生态治理与场景预设、本地壁纸引擎、界面汉化于一体 | 14 | ⛔ |
| [radosgw-admin](https://github.com/nycanshu/radosgw-admin) | nycanshu/radosgw-admin | Node.js SDK for the Ceph RADOS Gateway Admin Ops API — manage users, buckets, quotas and rate limits programmatically. Zero dependencies, TypeScript, dual ESM/CJS. | 14 | ✅ |
| [asterisk-audiosocket](https://github.com/ictinnovations/asterisk-audiosocket) | ictinnovations/asterisk-audiosocket | Dependency-free Asterisk AudioSocket protocol implementation for Node.js. TypeScript, framed slin16 codec, paced playback, barge-in. | 14 | ✅ |
| [date-light](https://github.com/flyingsquirrel0419/date-light) | flyingsquirrel0419/date-light | Zero-dependency, ~3.11KB minzipped, fully typed date utility library | 14 | ✅ |
| [gm-storage](https://github.com/chocolateboy/gm-storage) | chocolateboy/gm-storage | An ES6 Map wrapper for the synchronous userscript storage API | 13 | ✅ |
| [codenames](https://github.com/kriasoft/codenames) | kriasoft/codenames | A tiny, zero-dependency library for generating memorable codenames from numbers. | 13 | ✅ |
| [freeswitch-esl-node](https://github.com/ictinnovations/freeswitch-esl-node) | ictinnovations/freeswitch-esl-node | Dependency-free FreeSWITCH Event Socket (ESL) client for Node.js. TypeScript, correct Content-Length framing, bgapi, events, auto-reconnect, ESM + CommonJS. | 13 | ✅ |
| [react-goftino-snippet](https://github.com/moh3n007/react-goftino-snippet) | moh3n007/react-goftino-snippet | Zero-dependency React component wrapping the Goftino live-chat widget — typed events (onReady, onOpen, onSendMessage...), full API method coverage, and custom-UI support. Published on npm (@mohsen007/react-goftino), TypeScript, CI-tested across Node 10/12/14 and 3 OSes. | 12 | ⛔ |
| [business-hours](https://github.com/chatwoot/business-hours) | chatwoot/business-hours | A tiny (&gt; 1kb) library to handle business hours on the browser | 12 | ⛔ |
| [repair-json-stream](https://github.com/prxtenses/repair-json-stream) | prxtenses/repair-json-stream |  | 12 | ✅ |
| [autokill-purge](https://github.com/EternalNight996/autokill-purge) | EternalNight996/autokill-purge | 🍊 梦神破甲 · autokill-purge —— 三宿主（DSH / MengBot / AutoKill）破甲控制台：🧩 83 条宿主补丁可视化 · 🧪 载荷生成 · 🎒 装备发放 · 🧠 记忆库 · 🔌 MCP · 🧯 备份还原与一键装/卸 · 🪟 Windows 桌面落地（asar） · ⚡ 零依赖 Node · MIT | 12 | ✅ |
| [Telesense](https://github.com/EbParsa/Telesense) | EbParsa/Telesense | Behavioural Telemetry SDK | 12 | ✅ |
| [tg-rich-messages](https://github.com/vdistortion/tg-rich-messages) | vdistortion/tg-rich-messages | Platform-independent TypeScript builder for Telegram Rich Messages (HTML mode), compatible with Bot API 10.3. Zero dependencies, fully typed, tree-shakeable. | 12 | ✅ |
| [gitskins](https://github.com/Furina-he/gitskins) | Furina-he/gitskins | Curated Light & Dark SVG skins, 4-col Bento & zero-503 GitHub Actions live widgets, and Repo Skins — 30s live preview studio & AI Agent SKILL.md. | 12 | ⛔ |
| [kilid](https://github.com/farskid/kilid) | farskid/kilid | Fast and efficient TypeScript keyboard, mouse and pointer management | 12 | ✅ |
| [saborter](https://github.com/TENSIILE/saborter) | TENSIILE/saborter | 🚀 🔥 A simple and efficient JavaScript/TypeScript library for canceling asynchronous requests using AbortController | 11 | ✅ |
| [ocelin](https://github.com/m-sanchez/ocelin) | m-sanchez/ocelin | Ocelin: a local Windows companion for Codex and Claude. Live sessions, app memory, conversation previews, searchable history and selectable taskbar integrations. | 11 | ⛔ |
| [metrice](https://github.com/GokturkA1/metrice) | GokturkA1/metrice | Zero-dependency post-quantum (ML-KEM-768) P2P mesh network with 3-hop onion routing, CGNAT reverse tunnels, and native SSH-2. | 11 | ⛔ |
| [CCUsageX](https://github.com/MHJoy99/CCUsageX) | MHJoy99/CCUsageX | Local, zero-dependency dashboard for Claude Code usage: every prompt, token, cache hit and API-equivalent dollar, from Claude Code's own logs. Live demo inside. | 11 | ⛔ |
| [halloween.js](https://github.com/rogulia/halloween.js) | rogulia/halloween.js | Zero-dependency Halloween effects for any website. | 11 | ✅ |
| [Content-Agent-Kit](https://github.com/XuHo-IT/Content-Agent-Kit) | XuHo-IT/Content-Agent-Kit | Nói với AI bằng tiếng Việt → tìm chủ đề hot, soi đối thủ, viết bài, dựng video 9:16 với 130 template (có video kể chuyện, giọng đọc tiếng Việt), duyệt rồi mới đăng; kèm bộ công cụ chạy quảng cáo Facebook cho shop. Cài làm skill cho Claude Code hoặc dùng với Antigravity. Phần lớn miễn phí, MIT. | 11 | ⛔ |
| [chaoxing-score-booster](https://github.com/ganglonggg/chaoxing-score-booster) | ganglonggg/chaoxing-score-booster | 超星学习广场（形势与政策/通识课）章节自测自动化 Agent Skill：基于 Chrome DevTools Protocol，Node.js 22+ 零依赖，跨平台 | 11 | ⛔ |
| [model-picker](https://github.com/zanwei/model-picker) | zanwei/model-picker | Dark reasoning mixer model picker as a zero-dependency Web Component (MIT) | 11 | ⛔ |
| [cleandrop](https://github.com/mahdyarmonfared/cleandrop) | mahdyarmonfared/cleandrop | ⚡ Smart, safe, and lightning-fast downloads & desktop auto-organizer CLI with dry-run and undo support. | 11 | ⛔ |
| [string-builder](https://github.com/halil/string-builder) | halil/string-builder | Fast, zero-dependency string builder for Node.js — ESM, CommonJS & TypeScript support. Format specifiers, method chaining, prepend, replace, appendJoin and more. | 10 | ✅ |
| [mycal](https://github.com/AungMyoKyaw/mycal) | AungMyoKyaw/mycal | Zero dependency Myanmar Calendar library for TypeScript. Convert Gregorian dates to Myanmar calendar with Thingyan, Watat years, and Buddhist Era. | 10 | ✅ |
| [sans-schema](https://github.com/funkjunky/sans-schema) | funkjunky/sans-schema | 🕸️ Schemaless Normalizer. No config needed to get started. Minimal config needed for all use cases. | 10 | ⛔ |
| [sChart](https://github.com/facejiong/sChart) | facejiong/sChart | simple svg charts with zero dependencies | 10 | ⛔ |
| [js-message](https://github.com/RIAEvangelist/js-message) | RIAEvangelist/js-message | A tiny, normalized JavaScript and JSON message envelope for every runtime boundary | 10 | ✅ |
| [markdown-regex](https://github.com/LLazyEmail/markdown-regex) | LLazyEmail/markdown-regex | Set of constants that can help you to parse markdown content | 10 | ✅ |
| [semola](https://github.com/leonardodipace/semola) | leonardodipace/semola | ⚡ Zero-dependency TypeScript toolkit for Bun backends. Typed REST APIs, Redis queues, ORM, durable workflows, caching, auth & i18n. | 10 | ✅ |
| [femtocolors](https://github.com/delucis/femtocolors) | delucis/femtocolors | A microscopic, zero-dependency library for styling terminal text in Node.js | 10 | ✅ |
| [wordpaste](https://github.com/smrifat1411/wordpaste) | smrifat1411/wordpaste | Clean Microsoft Word clipboard HTML on paste and keep the equations editable. OMML and MathML to LaTeX. 3.6 kB, zero dependencies, works with Tiptap, ProseMirror, Lexical or plain contenteditable. | 10 | ✅ |
| [grabfold](https://github.com/javocsoft/grabfold) | javocsoft/grabfold | A page-turn you can grab anywhere: realistic page flip for the web where the page folds from the exact point you take hold of it. Flicks, hover peeks, hard covers, RTL and calendar bindings, optional WebGL curl and sounds. Zero dependencies, with React, Vue, Svelte and Web Component adapters. | 10 | ✅ |
| [manga-viewer](https://github.com/tokagemushi999/manga-viewer) | tokagemushi999/manga-viewer | Webブラウザで動く、依存ゼロの漫画・コミックビューアです。右綴じ／左綴じ、見開き、ピンチズーム、スワイプ、しおり、PWA対応。MITライセンスでご利用いただけます。 / A standalone, zero-dependency manga & comic viewer for the web (RTL/LTR, spread, pinch-zoom, swipe, bookmarks, PWA-aware). | 10 | ⛔ |
| [anymirror](https://github.com/anymirror-dev/anymirror) | anymirror-dev/anymirror | Verified content over dumb hosts: fetch from any untrusted HTTP mirror and verify every byte against a CID. Zero-dependency readers, a Rust packer, and verified PMTiles maps (veritiles). | 10 | ✅ |
| [fast-pixelizer](https://github.com/handsupmin/fast-pixelizer) | handsupmin/fast-pixelizer | Fast, zero-dependency image pixelation for browser and Node.js | 10 | ✅ |
| [research-cockpit](https://github.com/sanngotall/research-cockpit) | sanngotall/research-cockpit | Agent-maintained project cockpit: a zero-dependency offline dashboard (trajectory flowchart + hypothesis-space graph + pending decisions) that keeps humans in command of agent-run projects. | 10 | ⛔ |
| [hermitstash](https://github.com/dotCooCoo/hermitstash) | dotCooCoo/hermitstash | Post-quantum encrypted, self-hosted file sharing. ML-KEM-1024 + P-384 hybrid crypto, zero plaintext on disk, one-command deploy. 🦀 | 10 | ⛔ |
| [bitwrench](https://github.com/deftio/bitwrench) | deftio/bitwrench | bitwrench is a javascript front end and ui library which provides updates, components, and works with zero dependancies | 9 | ✅ |
| [traefikjam](https://github.com/jojobyte/traefikjam) | jojobyte/traefikjam | A tiny (zero dependency) Node.js CLI utility to convert Traefik Let's Encrypt certificates from acme.json to PEM files | 9 | ✅ |
| [jsjs](https://github.com/nusr/jsjs) | nusr/jsjs | JavaScript interpret JavaScript.Zero dependencies. | 9 | ⛔ |
| [quickwind](https://github.com/recabasic/quickwind) | recabasic/quickwind | Quickwind is a fast and efficient Tailwind CSS build tool. | 9 | ⛔ |
| [extreme-router](https://github.com/liorcodev/extreme-router) | liorcodev/extreme-router | A high-performance, tree-based router for JavaScript and TypeScript, featuring a powerful plugin system for extreme extensibility | 9 | ✅ |
| [knowledge-as-code-template](https://github.com/snapsynapse/knowledge-as-code-template) | snapsynapse/knowledge-as-code-template | A template for building structured, self-healing, agent-accessible knowledge bases. Zero dependencies. Git-native. Ontology-driven. Multi-output. | 9 | ⛔ |
| [Lab-Bench](https://github.com/Superkobexf/Lab-Bench) | Superkobexf/Lab-Bench | AI-native software aim to help supervisors to manage their postgraduate students. | 9 | ⛔ |
| [cc-hud](https://github.com/WaterTian/cc-hud) | WaterTian/cc-hud | Compact Claude Code statusline + native Codex CLI footer preset — model, effort, context, agents, rate limits, workspace. Zero-dependency, crash-free on Windows | 9 | ✅ |
| [novel-studio](https://github.com/bbaz123/novel-studio) | bbaz123/novel-studio | Local-first AI writing studio for 100+ chapter novels: foreshadowing, character state and worldbuilding consistency gates. Node.js + SQLite, zero npm deps. 小说创作工坊 | 9 | ⛔ |
| [fileway](https://github.com/Goldenhub/fileway) | Goldenhub/fileway | file storage abstraction engine built for the modern JavaScript/TypeScript ecosystem | 9 | ✅ |
| [oh-my-fable](https://github.com/didrod205/oh-my-fable) | didrod205/oh-my-fable | oh-my-fable — Fable 5's way of working a long task (plan first, self-correct, never lose the thread), as a model-agnostic agent harness. The run lives in one serializable RunContext, checkpointed every step, so a crash is a pause. Zero deps, deterministically testable. | 9 | ✅ |
| [web-card-game-skill](https://github.com/mars-tw/web-card-game-skill) | mars-tw/web-card-game-skill | 純原生（零依賴）網頁卡牌遊戲的 Claude Code Skill：關鍵字技能對戰、開卡包、星級閃卡、主題切換，整合 Grok/GPT 生成卡牌美術。 | 9 | ⛔ |
| [xiumi-api](https://github.com/LING71671/xiumi-api) | LING71671/xiumi-api | 秀米（xiumi.us）非官方全站 API 与零依赖客户端 · 308 接口 / 649 字段 / 42 项写操作实测 | 9 | ⛔ |
| [packmar.js](https://github.com/krutoo/packmar.js) | krutoo/packmar.js |  Simplest vanilla JavaScript library for create components-based UI. | 8 | ⛔ |
| [node-file-upload](https://github.com/jacdebug/node-file-upload) | jacdebug/node-file-upload | Pure nodejs file upload with zero dependencies. | 8 | ⛔ |
| [nif-dni-nie-cif-validation](https://github.com/josegoval/nif-dni-nie-cif-validation) | josegoval/nif-dni-nie-cif-validation | Validate Spanish NIF, DNI, NIE and CIF numbers in JavaScript/TypeScript. Official rules (BOE/AEAT), zero dependencies, typed, ESM+CJS, messages in 5 languages. | 8 | ✅ |
| [convert-bech32-address](https://github.com/jasbanza/convert-bech32-address) | jasbanza/convert-bech32-address | Bech32 address converter library for node.js & JavaScript for browsers | 8 | ✅ |
| [react-hookz-kit](https://github.com/huynhson0809/react-hookz-kit) | huynhson0809/react-hookz-kit | Essential React hooks for everyday development. Zero dependencies. TypeScript-first. Tree-shakeable. | 8 | ⛔ |
| [patch-files](https://github.com/tyhopp/patch-files) | tyhopp/patch-files | Manage patches for node_modules | 8 | ⛔ |
| [the-finger](https://github.com/nordskill/the-finger) | nordskill/the-finger | Simple JS library for touch gestures detection and recognition. | 8 | ✅ |
| [ai-course-helper](https://github.com/sqyCoder/ai-course-helper) | sqyCoder/ai-course-helper | 网课助手（Manifest V3 浏览器扩展）：视频任务自动连播 + 测验题自动求解填充｜五路可插拔答题引擎（网页版大模型 / 自建中转 / 本地题库 / Ollama / 原服务）。纯本地 DOM 操作，不上传账号、不修改课程数据。仅供技术学习与研究。 | 8 | ⛔ |
| [playthrou](https://github.com/diip3sh/playthrou) | diip3sh/playthrou | Scripted product demos on your real UI. A cursor that glides, clicks and types, and a camera that zooms in on what matters. Zero dependencies. | 8 | ✅ |
| [mcd-blindbox-dex](https://github.com/william0116/mcd-blindbox-dex) | william0116/mcd-blindbox-dex | 麦麦盲盒图鉴 · 把麦当劳官方 MCP 的真实在售菜单收集成一本图鉴 \| 每天免费扭一次，99 款集齐为止 \| 零依赖 · 全程只读 | 8 | ⛔ |
| [tiny](https://github.com/onmax/tiny) | onmax/tiny | Tiny, fast, dependency-free drop-in parsers: tinyaml, tinyjson5, tinyini | 8 | ✅ |
| [kanji-data](https://github.com/sepTN/kanji-data) | sepTN/kanji-data | A distilled, offline-first Kanji database for Node.js. 13,000+ characters mapped into lazy-loading shards for zero dependencies and instant serverless cold starts. | 8 | ✅ |
| [oh-my-search](https://github.com/mameikagou/oh-my-search) | mameikagou/oh-my-search | Zero-dependency multi-source web search & clean page fetch for humans and AI agents (CLI + MCP + Pi + SKILL.md) — works out of the box with no API keys. | 8 | ⛔ |
| [vicem](https://github.com/RAKKUNN/vicem) | RAKKUNN/vicem | Zero-dependency AI agent context baton & diet suite. Hand off sessions between Claude Code, Codex, Gemini, and Cursor with 80% fewer tokens. | 8 | ✅ |
| [barterscore](https://github.com/barterscoreengine/barterscore) | barterscoreengine/barterscore | A Local-First library for Collapse Informatics and Off-Grid Economics | 8 | ⛔ |
| [logstrip](https://github.com/mrwogu/logstrip) | mrwogu/logstrip | Library that compresses massive CI/system logs into dense, AI-ready error context, reducing LLM input tokens and filtering noise with streaming-safe parsing. | 8 | ✅ |
| [cnki-search](https://github.com/yixin-1024/cnki-search) | yixin-1024/cnki-search | Zero-dependency Node.js CLI for searching Chinese academic literature on CNKI (知网) — no auth, no API key, no browser. 零依赖知网检索命令行。 | 8 | ⛔ |
| [contribution-fx](https://github.com/Sur1ive/contribution-fx) | Sur1ive/contribution-fx | Turn your GitHub contribution graph into animated SVG art: circuit boards, candlestick stock charts, neon, constellations and more. Zero-dependency GitHub Action. | 8 | ⛔ |
| [simple-builder](https://github.com/Acro/simple-builder) | Acro/simple-builder | Tiny SQL builder that keeps your SQL visible. A safe sql`` tagged template plus the classic ? partials API → { text, values } for pg, mysql & mysql2. Zero dependencies, TypeScript, CJS+ESM. | 7 | ⛔ |
| [get-wild](https://github.com/chocolateboy/get-wild) | chocolateboy/get-wild | Extract nested properties from an object with support for wildcards | 7 | ✅ |
| [date-range-picker](https://github.com/danjohnson95/date-range-picker) | danjohnson95/date-range-picker | A zero-dependency native web component for selecting date ranges 🗓 | 7 | ⛔ |
| [react-dispatch](https://github.com/yaohuangguan/react-dispatch) | yaohuangguan/react-dispatch | Tiny, dependency-free, type-safe event dispatcher for React, TypeScript, Node.js and browsers. ESM/CJS, typed event maps, once/off/clear. | 7 | ✅ |
| [waffle-chart](https://github.com/chiangs/waffle-chart) | chiangs/waffle-chart | Waffle chart for better storytelling with data. | 7 | ✅ |
| [dominate-color-js](https://github.com/Dominate-color/dominate-color-js) | Dominate-color/dominate-color-js | 🔎 dominate-color-js is a library for finding the dominant color in PNG, JPEG and WEBP images using the KMeans++ algorithm. It can extract the primary color and its hue in RGBA format and convert it. | 7 | ✅ |
| [acmejs](https://github.com/clshortfuse/acmejs) | clshortfuse/acmejs | Zero-dependency ACME Client | 7 | ⛔ |
| [zephyr-events](https://github.com/ebogdum/zephyr-events) | ebogdum/zephyr-events | Ultra-fast ES2023 event emitter with 889B bundle size and race-condition safety | 7 | ✅ |
| [moqt-js](https://github.com/shiguredo/moqt-js) | shiguredo/moqt-js | MOQT (Media over QUIC Transport) client library | 7 | ✅ |
| [google-apple-maps-converter](https://github.com/steven-panxd/google-apple-maps-converter) | steven-panxd/google-apple-maps-converter | Convert Google Maps links to Apple Maps and Apple Maps links to Google Maps. Supports maps.app.goo.gl & maps.apple short links, places, pins, searches and directions. Zero dependencies. | 7 | ✅ |
| [nanochart](https://github.com/highfeed/nanochart) | highfeed/nanochart | Tiny zero-dependency canvas charting library with a plugin core and Telegram-style themes | 7 | ✅ |
| [codeshelf](https://github.com/muhammad-hassnain/codeshelf) | muhammad-hassnain/codeshelf | A local, zero-dependency dashboard to monitor, search, and reply to your Claude Code sessions — grouped by status, not alphabetically. | 7 | ⛔ |
| [geomotion](https://github.com/hacimertgokhan/geomotion) | hacimertgokhan/geomotion | Hand-drawn morphing line animations from simple shapes. Zero-dependency JS engine + live studio, CLI, MCP server & Claude skill. Export animated SVG, Lottie, HTML or a shareable link. | 7 | ⛔ |
| [LGPDer](https://github.com/azevedo1z/LGPDer) | azevedo1z/LGPDer | Open source consent manager for the Brazilian LGPD: banner, preferences center, script blocking and Google Consent Mode v2, with zero runtime dependencies. | 7 | ✅ |
| [sigmap-vscode](https://github.com/manojmallick/sigmap-vscode) | manojmallick/sigmap-vscode | SigMap AI context engine — VS Code extension. 96.9% token reduction, 80.0% retrieval hit@5, 29 languages. Works with Copilot, Claude, Cursor, Windsurf, Gemini. | 7 | ⛔ |
| [meniscus-liquid-nav](https://github.com/hasib41/meniscus-liquid-nav) | hasib41/meniscus-liquid-nav | A bottom navigation bar whose top edge behaves like a liquid surface: the selected tab is a bead the bar dips beneath, and the trough leans and stretches with the speed of the trip. Zero dependencies. | 7 | ⛔ |
| [retrostrap](https://github.com/retrostrap/retrostrap) | retrostrap/retrostrap | Build like it's 2026, look like it's 1999. A CSS+JS framework for the era-authentic web: responsive, accessible, zero dependencies. | 7 | ✅ |
| [scratchboard](https://github.com/darecstowell/scratchboard) | darecstowell/scratchboard | A kanban board for the markdown tickets already in your repo. One npx command, nothing installed, nothing written. | 7 | ✅ |
| [sasaki-agent](https://github.com/peachcardinal/sasaki-agent) | peachcardinal/sasaki-agent | Личный агент поиска работы: 19 источников вакансий, локальный пульт с фильтрами и трекером откликов. Работает на твоём компьютере. | 7 | ⛔ |
| [agy-lens](https://github.com/Aoike123/agy-lens) | Aoike123/agy-lens | All-in-one local cockpit & CLI for Antigravity 2.0: exact context window, live tok/s, 5h & weekly quotas, cycle dollar value & waste tracker, opt-in auto-wake, project subagent spend, and 6-style WebGL/Pixel share cards (Live Photo/MP4/GIF). Pure Node 24, 0 deps. | 7 | ⛔ |
| [seq](https://github.com/njlr/seq) | njlr/seq | Useful functions for manipulating JavaScript generators ⛓️ | 6 | ✅ |
| [puremock](https://github.com/orels1/puremock) | orels1/puremock | A zero-dependency mock api server ⚡️ | 6 | ✅ |
| [vally](https://github.com/on3iro/vally) | on3iro/vally | Zero-dependency ES6 form field validation library | 6 | ✅ |
| [http-response-status-code](https://github.com/Skillnter/http-response-status-code) | Skillnter/http-response-status-code | All HTTP Status Codes from Wikipedia - List of HTTP status codes | 6 | ✅ |
| [AkadeniaHelpers](https://github.com/akadenia/AkadeniaHelpers) | akadenia/AkadeniaHelpers | Zero-dependency TypeScript utility library covering dates, strings, objects, maps, files, and more — modular and tree-shakeable. | 6 | ✅ |
| [QuickUI](https://github.com/pardnchiu/QuickUI) | pardnchiu/QuickUI | (package) A vanilla JavaScript framework with block-based rendering, data binding in plain HTML templates, and runtime i18n | 6 | ✅ |
| [happy-birthday-animation](https://github.com/winanda150/happy-birthday-animation) | winanda150/happy-birthday-animation | Aplikasi ucapan ulang tahun interaktif berbasis HTML5 Canvas & Vanilla JS. Menghadirkan simulasi partikel kembang api (60 FPS), tipografi pelangi bercahaya, fisika balon melayang kurva Bezier, dan pemutar audio interaktif tanpa dependensi eksternal. | 6 | ⛔ |
| [cyber-toast-js](https://github.com/hsr88/cyber-toast-js) | hsr88/cyber-toast-js | A Sci-Fi / Cyberpunk notification library with glitch animations and typewriter effects. | 6 | ⛔ |
| [pw-punch](https://github.com/idtpanic/pw-punch) | idtpanic/pw-punch | 🔐 Ultra-lightweight password hashing & token signing with WebCrypto. Zero dependencies. Edge-native. Built for Cloudflare, Deno, Bun, and Vercel. | 6 | ✅ |
| [is-fast-internet](https://github.com/okasi/is-fast-internet) | okasi/is-fast-internet | Zero-dependency browser check for fast internet — reliable even in censored countries | 6 | ✅ |
| [fca-unofficial](https://github.com/yohannzapata/fca-unofficial) | yohannzapata/fca-unofficial | Unofficial Facebook Messenger client library for Node.js, written in TypeScript. Typed API, secure local session storage, reliable reconnects, zero runtime dependencies. For personal use with your own account. Work in progress. | 6 | ⛔ |
| [svelte-idb](https://github.com/Michael-Obele/svelte-idb) | Michael-Obele/svelte-idb | Zero-dependency, SSR-safe, Svelte 5 runes-native IndexedDB wrapper, an alternative to Dexie.js | 6 | ✅ |
| [cmc-proxy](https://github.com/cwf818/cmc-proxy) | cwf818/cmc-proxy | Reverse-proxy a GOAT/commandcode AI subscription to localhost for Claude Code & Codex — OpenAI/Anthropic/Responses tri-protocol conversion, unified model routing, auto failover rotation & prefix-cache-friendly transforms. Zero-dependency single file (Node.js 18+). | 6 | ⛔ |
| [ippon-slides](https://github.com/under18dev/ippon-slides) | under18dev/ippon-slides | 1 枚 1 メッセージのスライドを Markdown から作る CLI。HTML 1 ファイルと PDF を出力 | 6 | ✅ |
| [dsh-remote-agent](https://github.com/zbzbhs/dsh-remote-agent) | zbzbhs/dsh-remote-agent | 把另一台电脑变成你 DSH 的远程 Agent 同事：任务在副机本地持久跑，主机只收 handoff 摘要与产物清单 \| Turn another computer into a remote agent worker for your DSH: tasks run & persist on the worker, the hub only receives a handoff summary + artifact manifest | 6 | ✅ |
| [xiaoai-jukebox](https://github.com/ziyang89/xiaoai-jukebox) | ziyang89/xiaoai-jukebox | 办公室和家里的共享点歌台：手机扫码点歌，小爱音箱接着放。零依赖单文件后端，本地曲库秒播 / 投票切歌 / 点赞插队 / 点歌打榜 / 随机电台 / 定时关闭。 | 6 | ⛔ |
| [csvloom](https://github.com/baozdemir/csvloom) | baozdemir/csvloom | Fast, safe CSV parser and writer for JavaScript and TypeScript: a drop-in replacement for Papa Parse on strings, 2.6× faster on average, plus streaming with async iterators, errors with positions, repair, Excel presets, Standard Schema validation and formula escaping. Zero dependencies, no eval. Runs in Node, Deno, Bun, browsers and edge runtimes. | 6 | ✅ |
| [ContextPocket](https://github.com/Wink305/ContextPocket) | Wink305/ContextPocket | 辅助上下文记忆：把每轮开发对话记成项目本地的纯 Markdown，���对话、跨 Agent 都能接着读。零依赖 · MCP · 不联网。 | 6 | ⛔ |
| [MMTR](https://github.com/CRTNET8866/MMTR) | CRTNET8866/MMTR | Memorable Memory To Remember: a human-memory-inspired memory layer for agents. It forgets on purpose - fact/gist/affect decay channels, associative graph, six-dimensional relation state, prospective memory. Zero dependencies, Node 22+, node:sqlite. | 6 | ⛔ |
| [WebDSO](https://github.com/china794/WebDSO) | china794/WebDSO | 纯原生网页示波器 \| Zero-dependency oscilloscope. 8通道 WebGL 实时波形 · FFT · Web Serial · 零依赖. 开袋即食 | 6 | ⛔ |
| [Luxel-design-studio](https://github.com/Swif-7/Luxel-design-studio) | Swif-7/Luxel-design-studio | Small design tools that run in your browser: flow shaders, UI specs, image compression, screenshot mockups and animated charts. 设计师的浏览器小工具��。 | 6 | ⛔ |
| [easy-vue](https://github.com/easy30/easy-vue) | easy30/easy-vue | Node-free Vue 3 SFC compiler: a single native binary compiles .vue/.ts to browser-ready ESM. Call it over HTTP from Java, Python or Go - no node_modules, no bundler, no build step. | 6 | ⛔ |
| [imagepipe](https://github.com/imagepipe/imagepipe) | imagepipe/imagepipe | Zero-dependency, TypeScript-first image editing for the browser - chainable, immutable, tree-shakeable, and WebGL2-accelerated. | 6 | ✅ |
| [AI-Junk-Remover](https://github.com/unfoldingdimensions/AI-Junk-Remover) | unfoldingdimensions/AI-Junk-Remover | Windows-only local WebUI that inventories the 24 AI IDEs, CLIs and agents on your PC - Claude Code, Codex, Cursor, Copilot and more - itemizes the caches, logs and updater junk they leave behind, and deletes it to the Recycle Bin. Zero dependencies, plain Node.js. | 6 | ⛔ |
| [kashier-sdk](https://github.com/KareemAdelAwwad/kashier-sdk) | KareemAdelAwwad/kashier-sdk | Unofficial, zero-dependency, cross-runtime TypeScript SDK for the Kashier Payment Gateway (Node 20+, Bun, Cloudflare Workers). | 6 | ⛔ |
| [lingshu](https://github.com/123456qwerty-666/lingshu) | 123456qwerty-666/lingshu | 本机运行的微信 AI 助手平台：中文控制台 + 插件系统 + 带艾宾浩斯遗忘曲线的记忆 + 联网搜索 + AI 绘图。零依赖，纯 Node.js。 | 6 | ⛔ |
| [fa-text-utils](https://github.com/mmdju/fa-text-utils) | mmdju/fa-text-utils | Tiny Persian text helpers for search: yeh/kaf folding, Persian digits, ZWNJ variants. Zero dependencies. | 6 | ⛔ |

<!-- REGISTRY_TABLE_END -->

---

## Getting Started

### Accessing the Registry

The primary way to access the registry data is by using the `registry.json` file directly from this repository. You can:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/simbo1984/zero-dep-npm-registry.git
    cd zero-dep-npm-registry
    ```
    Then, you can access the `registry.json` file locally.

2.  **Download `registry.json`:** You can fetch the latest `registry.json` file directly using tools like `curl` or `wget`, or by integrating it into your build process.

### Example Usage (Node.js)

Here's a simple Node.js example demonstrating how to load and filter packages from `registry.json`:

```javascript
// Assuming you have registry.json in the same directory
const fs = require('fs');
const path = require('path');

try {
    const registryPath = path.join(__dirname, 'registry.json');
    const rawData = fs.readFileSync(registryPath, 'utf-8');
    const registry = JSON.parse(rawData);

    // Example: Find packages related to 'CLI'
    const cliPackages = registry.filter(pkg =>
        pkg.keywords.includes('cli') ||
        pkg.description.toLowerCase().includes('cli')
    );

    console.log(`Found ${cliPackages.length} CLI-related zero-dependency packages:`);
    cliPackages.slice(0, 5).forEach(pkg => {
        console.log(`- ${pkg.name} (${pkg.fullName}): ${pkg.description}`);
    });

} catch (error) {
    console.error("Error loading or processing registry:", error);
}
```

---

## Registry Format

Each entry in `registry.json` follows this structure:

```json
{
  "name": "package-name",
  "fullName": "owner/package-name",
  "description": "What the package does",
  "url": "https://github.com/owner/package-name",
  "npmName": "package-name",
  "stars": 1234,
  "ecosystem": "npm",
  "keywords": ["javascript", "zero-dependency", "..."]
}
```

Each entry in `blacklist.json` follow this structure:

```json
[
    "https://github.com/owner/package-name",
    "https://github.com/owner2/package-name"
]
```


---

## Updating the Registry

The registry is generated and maintained by scripts within this repository.

*   **`update-registry.js`**: This zero-dependency Node.js script queries the GitHub Search API for repositories tagged with `zero-dependency` in JavaScript or TypeScript. It generates the `registry.json` file.
    ```bash
    node src/update-registry.js
    ```

*   **`update-npm-names.js`**: This script queries the public npm search API and adds `npmName` when npm packages declare the corresponding GitHub repository. A single match is stored as a string; multiple exact matches are stored as an array of names because one GitHub repository can publish several libraries. It writes `null` when no match can be verified.
    ```bash
    node src/update-npm-names.js
    ```
    Use `node update-npm-names.js --dry-run --limit=10` to inspect a sample without changing the registry. The script waits 6 seconds between npm requests by default (the workflow uses 7 seconds), retries rate-limit responses using `Retry-After` and exponential backoff, and skips entries that already have a non-empty string or array `npmName`. Previously unresolved entries (`null`) are retried on a future run. Set `NPM_REQUEST_DELAY_MS` only when you need a slower or faster local test.

*   **`update-readme.js`**: This script takes the generated `registry.json` and updates the markdown table within this README file.
    ```bash
    node src/update-readme.js
    ```
    Run this after updating `registry.json` to reflect changes in the README.

### Automated updates with GitHub Actions

The [`Update registry`](.github/workflows/update-registry.yml) workflow runs the registry update, npm-name enrichment, and README update in order every Monday at 06:00 UTC. It can also be started manually from the **Actions** tab with **Run workflow**.

The workflow uses a `GITHUB_TOKEN` (fine grained) to query the GitHub API and, when `registry.json` or `README.md` changes, commits and pushes the generated files directly to the default branch. The repository must allow workflows to have **Read and write permissions** under **Settings → Actions → General → Workflow permissions**.

---

## Handling False Positives

While we strive for accuracy, the registry relies on GitHub topics and automated checks, which may occasionally lead to false positives (packages incorrectly tagged as zero-dependency). To address this:

*   **Identification Method:** Packages are primarily identified by the `zero-dependency` topic on GitHub.
*   **Update Process:** Updating the `blacklist.json` file
*   **Blacklisting:** Libraries identified as having undeclared dependencies will be temporarily blacklisted.
*   **Removal from Blacklist:** Package owners can request removal from the blacklist by demonstrating that all dependencies have been resolved and removed.

---

## Contributing

We welcome contributions to make this registry even more comprehensive and useful!

*   **Suggesting New Packages:** If you know of a zero-dependency npm package that should be included, please open an issue with a link to the package's repository and a brief description. We strongly suggest that you communicate with the package owner in order for him to add the topic to his repository.
*   **Reporting Issues:** If you find any inaccuracies in the registry or have suggestions for improvement, please open an issue.
*   **Pull Requests:** We appreciate pull requests for bug fixes, documentation improvements, or script enhancements. Please ensure your changes adhere to the project's coding standards and include relevant tests if applicable.

---

## Showcase Your Status

If you’d like to proudly display that your library is completely dependency-free, feel free to add one of our official badges to your README.md.

Copy and paste the Markdown code below into your project documentation:

[![zero-dependency-badge](media/zero-dependency.svg)](https://github.com/moshmodo/zero-dep-npm-registry)

```markdown 
[![zero-dependency-badge](https://raw.githubusercontent.com/moshmodo/zero-dep-npm-registry/refs/heads/main/media/zero-dependency.svg)](https://github.com/moshmodo/zero-dep-npm-registry)
```


---

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

---

## Code of Conduct

Please note that this project is released with a Contributor Code of Conduct. By participating in this project you agree to abide by its terms. You can find the full text at [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
