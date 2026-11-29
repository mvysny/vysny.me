# vysny.me — AGENTS.md

## What this is

The source of [vysny.me](https://vysny.me), Martin Vysny's homepage: a registry of what he has
built and written, on one hand-written HTML page that links out. GitHub Pages serves it as
static files. The blog, the projects and the app sites live elsewhere; this page only points at
them.

## Design docs

| File | Owns | Loaded |
|---|---|---|
| `README.md` | the pitch, how to preview, the collected facts about the owner | — |
| `AGENTS.md` (this) | invariants, the file map, conventions, commands | every turn |

Every fact lives in exactly one of these; the others link to it.

## Invariants

- **The page works without JavaScript.** The inline script only adds entry counts, `#id` deep links, expand-all and print-all; an entry that needs JS to be seen is a bug.
- **Every area `<details>` keeps its `id`.** `vysny.me/#vaadin` and friends are shared links; renaming one breaks them.
- **Only public facts.** The repo and the page are public: nothing from local-only repos, private notes, the owner's email or home network.
- **No `CNAME` file until `vysny.me`'s DNS points at GitHub Pages.** With it, `mvysny.github.io/vysny.me` redirects to a domain that does not resolve yet.

## Module map

- `index.html` — the whole page: header, the areas, the inline script.
- `style.css` — the look: light and dark palettes as custom properties, the tree lines, the phone layout.
- `favicon.svg` — the tree-branch icon.
- `.nojekyll` — makes GitHub Pages serve the files as they are, no Jekyll pass.

## Conventions

- **Hand-written HTML and CSS, no build step, no framework, no dependencies.**
- **Areas are directories, groups subdirectories:** lowercase monospace names with a trailing slash; areas start closed, groups start open.
- **An entry is `<a>name</a> <span class="what">lowercase phrase</span> <span class="meta">Language · year</span>`**; the year is when the repository was created, archived repos are left out (a variant link too), and variants (Maven/Gradle, Vaadin 8) are links inside `.what`, not entries of their own.
- **Post groups are `<ul class="tree posts">`**, a post's link being `https://mvysny.github.io/<filename without the date>/`; check it answers 200 before adding.
- **Colours only through the custom properties in `:root`**, each one defined for light and dark.

## Commands

- `python3 -m http.server 8765 --bind 127.0.0.1` — preview at http://127.0.0.1:8765/.
- Publishing: push to `main`; GitHub Pages serves the branch root.

## Maintenance of this file

Loaded every turn; cap 34 KB. Over it, in this order:
delete what has no home — status, history, class lists, what the code already says; trim
each line to its fact plus one clause and send the explanation home — why →
`design/decisions.md`, how across symbols → `design/architecture.md`, how in one symbol →
its doc comment, what upstream does → `design/research.md`; only then a module's own
`AGENTS.md`, peripheral modules first, never the core. Never paraphrase a lazy entry into a
line here.
