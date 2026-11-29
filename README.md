# vysny.me

The source of [vysny.me](https://vysny.me), Martin Vysny's homepage: a registry of what he has
built and written, on one hand-written HTML page that links out. GitHub Pages serves it as
static files. The blog, the projects and the app sites live elsewhere; this page only points at
them.

## Working on it

`index.html` is the whole page, `style.css` its look. Preview with
`python3 -m http.server 8765 --bind 127.0.0.1` and open <http://127.0.0.1:8765/>. Every area
deep-links by its id: <https://vysny.me/#vaadin>.

## Facts: raw material for the page

Collected from GitHub, GitLab, Codeberg, the blog and the project READMEs on 2026-11-29. The
page will show a selection of these, not all of them.

### Who

- **Martin Vysny**, software developer at **[Vaadin](https://vaadin.com)**, in **Helsinki**.
- Motto: **"First Principles Thinking"** (the blog says "Principles", the GitHub bio
  "Principle").
- Writes about simplicity, no magic and component-oriented programming. He's against MVC/MVP/MVVM,
  SOLID dogma and DRY taken too far.
- Favourite quotes (blog's About page): *"Complexity appeals to stupid people"* (Starting
  Strength); *"Never argue with stupid people…"* (Mark Twain); *"Premature optimization is the
  root of all evil"* (Donald Knuth).
- Languages over time: Java → **Kotlin** (2017–, "my personal favourite general programming
  language", 2023) → **Ruby** (2025–) for AI and TUI work.
- Linux desktop user (Ubuntu). He went to a MacBook and came back in 2025. Favours distro packages,
  rootless containers and self-hosting.

### Where online

| What | Where |
|---|---|
| Blog, 271 posts since 2017 | <https://mvysny.github.io/> |
| GitHub, 128 public repos, member since 2010 | <https://github.com/mvysny> |
| GitLab | <https://gitlab.com/mvysny> |
| Codeberg | <https://codeberg.org/mvysny> |
| X / Twitter | [@MartinVysny](https://twitter.com/MartinVysny) |
| Avatar | <https://avatars.githubusercontent.com/u/254091> |
| GitHub orgs | `vaadin`, `parttio` (Team Parttio), `vaadin-component-factory` |

### Vaadin

The biggest body of work: 87 blog posts, most of the starred repos.

- **Frameworks and libraries**
  - [Vaadin-on-Kotlin](https://github.com/mvysny/vaadin-on-kotlin) (191★): full-stack,
    statically-typed web apps on the JVM; site <https://vaadinonkotlin.eu/>
  - [Karibu-DSL](https://github.com/mvysny/karibu-dsl) (160★): Kotlin DSL for Vaadin
  - [Karibu-Testing](https://github.com/mvysny/karibu-testing) (139★): browserless,
    containerless UI unit testing for Vaadin
  - [Vaadin Boot](https://github.com/mvysny/vaadin-boot) (27★): Vaadin in embedded Jetty from
    `main()`, no Spring
  - [karibu-tools](https://github.com/mvysny/karibu-tools) (10★): the missing Vaadin utilities
  - [vaadin-simple-security](https://github.com/mvysny/vaadin-simple-security),
    [vaadin-blocking-dialogs](https://github.com/mvysny/vaadin-blocking-dialogs),
    [flow-graphics](https://github.com/mvysny/flow-graphics),
    [karibu-migration](https://github.com/mvysny/karibu-migration) (Vaadin 8 → 14+)
  - Data access: [jdbi-orm](https://gitlab.com/mvysny/jdbi-orm),
    [jdbi-orm-vaadin](https://gitlab.com/mvysny/jdbi-orm-vaadin),
    [ktorm-vaadin](https://github.com/mvysny/ktorm-vaadin), vok-orm (archived)
- **AI tooling for Vaadin**
  - [unified-test-mcp](https://github.com/mvysny/unified-test-mcp): an MCP server that lets an
    AI agent test a running Vaadin app in terms of components, not DOM nodes
  - [tinymcpserver](https://github.com/mvysny/tinymcpserver): minimal embeddable MCP server in
    pure Java
- **Example apps and starters**: vaadin-boot-example-{maven,gradle,maven-tomcat},
  [karibu-helloworld-application](https://github.com/mvysny/karibu-helloworld-application)
  (25★), [vaadin-kotlin-pwa](https://github.com/mvysny/vaadin-kotlin-pwa) (28★),
  beverage-buddy-{jooq,ktorm,vok}, vaadin-coroutines-demo, vaadin-loom, vaadin-tab-scope,
  vaadin-quarkus, playwright-perftest-vaadin
- **Hosting**: shepherd → shepherd-traefik → shepherd2-dokploy, a homebrew Heroku that builds
  git repos into containers
- **Notable posts**:
  [My Favorite Vaadin Architecture](https://mvysny.github.io/my-favorite-vaadin-architecture/),
  Vaadin 14 – The Missing Guide, Vaadin Server-Side Best Practices, Event Loop (Session Lock) in
  Vaadin, Vaadin and the Problem of Blocking Dialogs

### AI: local, private, in Ruby

- [pikuri](https://github.com/mvysny/pikuri): a small Ruby AI assistant you run on your own
  machine. It's a family of gems, uses local llama.cpp by default, and nothing leaves unless you
  opt in. Front-ends and add-ons:
  - [pikuri-tui](https://github.com/mvysny/pikuri-tui): terminal chat, coding agent, desktop
    assistant
  - [pikuri-webui](https://github.com/mvysny/pikuri-webui): server-driven web chat
  - [pikuri-workshop](https://github.com/mvysny/pikuri-workshop): the power tools (shell,
    coding agent, LSP, MCP, skills, memory), each in a cage
- [Puri](https://github.com/mvysny/puri): a privacy-first, Siri-style desktop assistant for
  Linux/GNOME; site <https://puri-ai.de>
- [streaming-markdown-parser](https://github.com/mvysny/streaming-markdown-parser): parses an LLM
  reply delta by delta
- Codeberg: [agentic-loop-demo](https://codeberg.org/mvysny/agentic-loop-demo) (smolagents in a
  few hundred lines of Ruby), local-rag
- **Notable posts**:
  [The LLM Trifecta, and Why It Isn't the Whole Answer](https://mvysny.github.io/llm-trifecta/),
  [Frameworks and Languages Fit for AI](https://mvysny.github.io/frameworks-fit-for-ai/), local
  RAG with llama.cpp, smolagents, So You Hooked ChatGPT Up to Your Gmail

### Terminal UIs (Ruby)

- [Tuile](https://github.com/mvysny/tuile): component-oriented terminal-UI framework for Ruby
  ("roof tile": small pieces composing into a whole)
- [virtui](https://github.com/mvysny/virtui): TUI for KVM/QEMU VMs via `virsh`, with an
  automatic memory balloon
- Ruby gems: [typemap](https://github.com/mvysny/typemap) (Hash ↔ class, type-checked),
  [ruby-voikko](https://github.com/mvysny/ruby-voikko) (Finnish morphology via FFI)

### Android

Both apps have their own sites and paying users.

- **[Aedict](https://aedict.eu/)**: Japanese dictionary for Android, with English and 10 more
  languages, kanji search, sentence analysis, quizzes and SRS. Its companion apps are Reader
  Popup, OCR, KanjiPad extension and KanjiDraw Practice. Code:
  [Aedict 2 sources](https://github.com/mvysny/aedict) (45★),
  [jputils](https://gitlab.com/mvysny/jputils)
- **[PhotoCloud](https://www.android-photo-frame.eu/)**: turns an old Android tablet into a
  digital photo frame; the only one with Nextcloud/ownCloud/WebDAV support. On
  [Google Play](https://play.google.com/store/apps/details?id=sk.baka.photoframe) and the
  [Amazon Appstore](https://www.amazon.com/gp/product/B0HPVCRFGQ)
- Android libraries: [konsume-xml](https://gitlab.com/mvysny/konsume-xml) (30★),
  [slf4j-handroid](https://github.com/mvysny/slf4j-handroid) (17★),
  [ankox](https://github.com/mvysny/ankox), [umn](https://github.com/mvysny/umn),
  [dirutils](https://github.com/mvysny/dirutils)

### Other JVM / Kotlin

- [dynatest](https://github.com/mvysny/dynatest) (22★, archived): testing framework without
  annotations
- [gphoto2-java](https://github.com/mvysny/gphoto2-java) (26★),
  [kotlin-unsigned-jvm](https://github.com/mvysny/kotlin-unsigned-jvm),
  [suckless-ascii-profiler](https://github.com/mvysny/suckless-ascii-profiler),
  [webmon](https://github.com/mvysny/webmon)
- Hardware: [renogy-klient](https://github.com/mvysny/renogy-klient) (solar charge controller
  over RS232, on a Raspberry Pi),
  [ktgpio-example-app](https://github.com/mvysny/ktgpio-example-app) (Kotlin/Native GPIO)

### Linux

- [ubuntu-systemd-boot-mok-shim](https://github.com/mvysny/ubuntu-systemd-boot-mok-shim),
  [lazyvim-ubuntu](https://github.com/mvysny/lazyvim-ubuntu)
- ~40 blog posts: Ubuntu, Secure Boot, LUKS, podman, Tailscale, Raspberry Pi, microk8s, Framework
  13 review, fingerprint readers

### Programming philosophy (essays)

- [Component-Oriented Programming](https://mvysny.github.io/component-oriented-programming/)
- [Composition Over Inheritance](https://mvysny.github.io/composition-over-inheritance/)
- [MVC/MVP/MVVM? No Thanks.](https://mvysny.github.io/mvc-mvp-mvvm-no-thanks/)
- [On Simplicity](https://mvysny.github.io/on-simplicity/), [No Magic!](https://mvysny.github.io/no-magic/)
- [Open Source Project – The Bringer of Gifts](https://mvysny.github.io/bringer-of-gifts/)
- Also: On Complexity, Fallacy of Future-Proof, Frameworkless/DIY, SOLID – not a fan, DRY Rot,
  Java Anti-Patterns

### For fun

- [easycraft](https://github.com/mvysny/easycraft): a block-building browser game for young kids
  (three.js, no install, no monsters)
- [threejs-3dmaze](https://github.com/mvysny/threejs-3dmaze): first-person 3D dungeon crawler
- [ev-fi](https://github.com/mvysny/ev-fi): electric vehicles in Finland

### Open questions for the owner

- Role and title at Vaadin, and since when? Anything about life before Vaadin?
- A contact on the page: an email (which one?), or only GitHub/X?
- Is X/Twitter still active? LinkedIn, Mastodon, Bluesky?
- A photo: the GitHub avatar, or a different one?
- Talks, conference appearances, articles outside the blog (vaadin.com blog)?
- Is there anything from the above to leave off?
