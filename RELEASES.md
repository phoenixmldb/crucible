# Releases

## 1.8.1 — unreleased

**YamlDotNet 18.1.2, for GHSA-r5w3-c3gf-w53h.**

### Security

- YamlDotNet 18.1.0 → 18.1.2. Before 18.1.2, a small YAML document with a self-aliasing anchored
  sequence used as a mapping key overflows the stack when `YamlStream.Load` hashes its nodes
  (GHSA-r5w3-c3gf-w53h, high). Crucible reads front matter and `crucible.yaml` with the typed
  deserializer, not `YamlStream`, so it did not reach that code. NuGet audit reports the
  advisory as NU1903, which fails the build with warnings as errors.

## 1.8.0 — 2026-12-22

**`PhoenixmlDb.Xslt` 3.4.0.**

### Engine

Takes `PhoenixmlDb.Xslt` from 3.3.0 to 3.4.0 (with `PhoenixmlDb.XQuery` 3.4.0 and
`PhoenixmlDb.Core` 2.9.0). The 3.4.0 breaking changes do not reach the built-in themes: they
use no `xsl:map-entry`, `xsl:array` or `xsl:record`, no json output method, and no `id`,
`element-with-id`, `idref`, `fn:path`, `fn:root` or `fn:transform`. A user theme that uses
these is affected as the engine notes describe.

## 1.7.0 — 2026-12-09

**`PhoenixmlDb.Xslt` 3.3.0 and Markdig 1.6.0. Code blocks no longer end with stray indentation.**

### Engine

Takes `PhoenixmlDb.Xslt` from 2.9.0 to 3.3.0, crossing the engine's 3.0.0 major version.
None of the breaking changes in 3.0.0–3.3.0 reaches Crucible's own code:

- Both stylesheets load with a file base URI, so the 3.2.0 rule that a relative URI with no
  base is an error (#485) does not apply to them.
- 3.3.0 checks every `as`-typed binding by the function conversion rules. The themes pass each
  typed function parameter one attribute or one string (`c:page-url` is the only typed
  function), which those rules accept.
- Crucible does not use the AST namespace dictionaries that 3.0.0 made read-only.
- The themes use no streaming, packages, `xsl:accept`, or schema-typed `as=`.

A user theme that does any of these is affected as the engine notes describe.

### Output changes

With `indent="yes"`, both themes and the sitemap now serialize in Saxon's layout (#559):

- **`<pre>` blocks end exactly where the code ends.** 2.9.0 wrote indentation between
  `</code>` and `</pre>`, which the HTML serializer must not do inside `pre`. Because `pre`
  keeps whitespace, this can show as an empty line at the bottom of a code box. The two sites
  had 2,054 such blocks, on 115 of 139 phoenixml.dev files and 27 of 45 pixault.dev files.
- An inline end tag stays on the line of its parent (`<a>…</a></li>`). Whitespace between
  two inline elements is unchanged everywhere.
- Boolean attributes are minimized: `hidden="hidden"` → `hidden`, `async="async"` → `async`.
- `sitemap.xml` puts `<urlset>` on the line after the XML declaration.

### .NET 11

- **crucible.cli ships net11.0 and net10.0 builds.** `dotnet tool install` picks the newest one
  the machine can run, so a machine with only .NET 10 keeps working. Both builds render
  phoenixml.dev byte-identically (139 files).
- **The repository builds with SDK 11.** `global.json` pins 11.0.100 (`rollForward:
  latestFeature`). With SDK 10 the solution still builds, for net10.0 only, and CI keeps a job
  that proves it.

### Packages

- **Markdig 1.3.2 → 1.6.0.** phoenixml.dev (139 files) and pixault.dev (45 files) build
  byte-identically on both versions.
- **Tests run on Microsoft.Testing.Platform.** xunit.v3 4.x (from 3.2.2) does not run under
  VSTest on the .NET 10 SDK. The new `global.json` selects the MTP runner, and
  `Directory.Build.props` turns it on for `*.Tests` projects. The VSTest-only packages
  `Microsoft.NET.Test.Sdk` and `xunit.runner.visualstudio` are removed. `coverlet.collector` is
  replaced by `coverlet.MTP` 10.1.1 (`dotnet test --coverlet`). `dotnet test Crucible.slnx`
  works as before. A VSTest `--filter` expression does not; use xunit's `--filter-class`,
  `--filter-method` or `--filter-query`.
- FluentAssertions stays at 6.12.2, the last MIT-licensed release.

### Verified

phoenixml.dev and pixault.dev were built from identical sources with a CLI on each engine.
The engines were confirmed distinct from `deps.json`.

| measure | phoenixml.dev | pixault.dev |
|---|---|---|
| files produced, 2.9.0 / 3.2.0 | 139 / 139 | 45 / 45 |
| files that differ | 127 | 37 |
| files with a difference other than whitespace and `hidden`/`async` minimization | 0 | 0 |
| `<pre>` differences that are not the removed trailing indentation | 0 | 0 |
| files where whitespace between inline elements changed | 0 | 0 |

The step from 3.2.0 to 3.3.0 changes no output: phoenixml.dev built with a CLI on each of the two
engines gives 139 files on each, all byte-identical. pixault.dev was not rebuilt for 3.3.0.

Tests: 163 of 163 pass on each target framework. `check-pins.sh` and
`check-release-train.sh 3.3.0` pass.

---

## 1.6.0 — 2026-10-26

**In-body links and `llms.txt` now use the same URLs as the rest of the site.**

### Fixed

- **In-body `.md` cross-links resolve to the site's URL form.** `[Upload API](../api/upload.md)`
  emitted `../api/upload.html`; it now emits `../api/upload`. A link to a directory's
  `index.md` collapses to the directory — `guides/index.md` → `guides/` — exactly as nav
  links, `canonical`, `og:url`, sitemap `<loc>` and search results already did.
- **`llms.txt` and `llms-full.txt` carry the same URLs.** Every entry had `.html` appended, so
  a site's root was advertised as `<base-url>index.html`. It is now `<base-url>`.

1.1.48 introduced `c:page-url` under the heading "URL construction is defined once", and it
was — for the producers written in XSLT, plus `search.js`, which mirrors the rule in
JavaScript. The two written in C# were never brought in, and kept appending `.html` for the
three months since. `Crucible.Core.Urls.PageUrl` is now the C# half of that rule; both call
it, and `PageUrlTests` pins it to the XSLT by text the same way `LinkFormatTests` already
pinned `search.js`.

On a host that serves clean URLs this meant a redirect on every internal prose link and every
`llms.txt` entry. Nothing broke — a 308 resolves, and the canonical page is the one that
indexes — but it spent crawl budget, put a hop on every internal link, and filled Search
Console's "Page with redirect" bucket with duplicates of pages that were already fine.

### Compatibility

Internal link hrefs change shape in built output. Crucible has emitted extensionless nav,
`canonical` and sitemap URLs since 1.1.48, so a host that does not resolve extensionless paths
already served a site whose navigation and canonical tags pointed at 404s; this finishes
applying that requirement rather than adding it. Cloudflare Pages, Netlify, Vercel, GitHub
Pages and S3-with-rewrites are unaffected apart from no longer issuing the redirects.

### Engine

Takes `PhoenixmlDb.Xslt` from 2.6.0 to 2.9.0. The pin had not moved since 2026-10-05 and
`check-pins.sh` had been failing on it; 2.7.0-2.9.0 are schema-awareness work that Crucible,
which validates nothing, does not reach. phoenixml.dev (125 pages, 138 files) and pixault.dev
(36 pages, 45 files) build byte-identically on both engines.

### Verified

The pixault.dev documentation (36 pages) built from identical sources on 1.5.0 and on this
release:

| measure | 1.5.0 | 1.6.0 |
|---|---|---|
| internal `.html` hrefs across all pages | 36 | 0 |
| `.html` URLs in `llms.txt` / `llms-full.txt` | 36 / 36 | 0 / 0 |
| image and script `src` attributes | — | identical, no change |
| distinct URLs produced, fetched against the live site | — | 37 of 37 answer `200`; none redirects |

---

## 1.5.0 — 2026-10-07

**Social link previews, a site icon, an analytics advisory, and `PhoenixmlDb.Xslt` 2.6.0.**

### New

- **Link-preview cards.** Optional `crucible.yaml` settings:

  ```yaml
  social:
    image: img/icon-256.png      # relative to base-url, or an absolute URL
    card: summary                # summary (square icon, default) or summary_large_image (1200x630)
    image-alt: Product name
    twitter-site: "@handle"
  favicon: favicon.png
  ```

  Both themes now emit `og:site_name`, `twitter:card`, `twitter:title` and `twitter:description`
  on every page, and `og:image` / `twitter:image` (+ alt), `twitter:site` and a `rel="icon"` link
  when configured. Without `social:` a page gets a text-only `summary` card, where it previously
  had no card at all. `og:title` now carries the site title as `<title>` does, so a shared home
  page no longer previews as just "Home".
- **No analytics is now a visible advisory.** A build that produces pages with no `analytics.ga4`
  prints `warning: No analytics configured …`. It is a new kind of result
  (`BuildResult.Advisories`) that `--strict` never escalates, because leaving analytics out is a
  legitimate choice. phoenixml.dev lost its GA tag silently when analytics went opt-in in 1.2.0.

### Engine

Takes `PhoenixmlDb.Xslt` from 2.4.0 to 2.6.0 (XQuery 2.6.0, Core 2.1.0).

### Verified

phoenixml.dev (286 pages) built three ways from the same source:

| comparison | result |
|---|---|
| this release on Xslt 2.4.0 vs on 2.6.0, `ParseOnly` intermediate XML | 0 of 288 files differ |
| the same, HTML with inter-tag whitespace normalised | 0 of 286 differ |
| the same, text inside every code block | 0 pages differ |
| 1.4.0 vs this release, HTML | only the new `<head>` tags, plus indentation |

The raw HTML differs on every page in indentation only: 2.6.0's serializer indents consistently,
where 2.4.0 drifted further right on each line. That includes the whitespace a `<pre>` carries
after its `</code>`, which renders the same. No content, link or code sample changed.

---

## 1.4.0 — 2026-09-28

**Takes `PhoenixmlDb.Xslt` from 2.2.0 to 2.4.0** (with XQuery 2.4.0). No Crucible source changed;
the engine did. That keeps phoenixml.dev rendered by the same engine its API reference documents.

### Verified

**The rendered site is byte-identical** in both pipeline stages, against the same docs source
(`phoenixml-docs` @ `700910a`):

| stage | files differing |
|---|---|
| `ParseOnly`: Markdown to intermediate XML | 0 of 118 |
| `TransformOnly`: XML to HTML | 0 of 116 |

The two arms were confirmed to differ before that result was trusted, since an A/B that runs one
engine twice gives the same clean diff. From each build's `deps.json`:

```
control:  PhoenixmlDb.Xslt/2.2.0  PhoenixmlDb.XQuery/2.2.0   (crucible 1.3.0)
new:      PhoenixmlDb.Xslt/2.4.0  PhoenixmlDb.XQuery/2.4.0   (this build)
```

That's expected, not suspicious. 2.4.0's behaviour changes are in streaming, `fn:transform`,
`fn:namespace-uri`'s type and `distinct-values`, and neither Crucible's stylesheets nor the site's
use any of them (grepped).

---

## 1.3.0 — 2026-09-26

**Takes `PhoenixmlDb.Xslt` from 2.1.0 to 2.2.0.** No Crucible source changed; the engine did.

Minor rather than patch because the engine carries behaviour changes — see `PhoenixmlDb.Xslt`
2.2.0 — even though none of them alter what this tool produces.

### Verified

134 tests pass, unchanged from the 2.1.0 pin.

**The rendered site is byte-identical**, both pipeline stages, against the same docs source
(`phoenixml-docs` @ `1be1049`):

| stage | files differing |
|---|---|
| `ParseOnly` — Markdown to intermediate XML | 0 of 116 |
| `TransformOnly` — XML to HTML | 0 of 116 |

The arms were confirmed to differ before that result was trusted — an A/B that silently runs one
engine twice produces exactly the same clean diff. Read from each build's `deps.json`:

```
control:  PhoenixmlDb.Xslt/2.1.0  PhoenixmlDb.XQuery/2.1.0
new:      PhoenixmlDb.Xslt/2.2.0  PhoenixmlDb.XQuery/2.2.0
```

So a release containing an O(n²) matching fix and nine correctness fixes changes this site's
output by nothing, which is the reassuring answer rather than a suspicious one: the site's
stylesheets do not use the constructs those fixes touch.

---

Releases are **tagged**, and the tag is the version. Pushing `v<version>` packs and
publishes `crucible.cli`; pushes to `main` build and test but never publish.

Headings below 1.1.76 cover a *range*, because until 77a49e9 CI published every
push to `main` with the version set to `1.1.${commit_count}` — one NuGet version
per commit, so the published history was a merge log rather than a record of
decisions. Those ranges are kept as-is; the highest version in a range is the
first one containing all of the work described.

## 1.2.0 — 2026-09-17

**Takes `PhoenixmlDb.Xslt` from 1.6.13 to 2.1.0.** No Crucible source changed; the engine did.

Minor rather than patch because `crucible.cli` **embeds** the engine — `PackAsTool` ships the
full publish output — so the engine's breaking change is a breaking change for any stylesheet
this tool renders.

### Why this release matters more than a version bump

The published `crucible.cli 1.1.76` carries, by its own `deps.json`:

```
PhoenixmlDb.Core/1.6.7   PhoenixmlDb.XQuery/1.6.12   PhoenixmlDb.Xslt/1.6.13
```

That is the pairing recorded as known-bad — Xslt 1.6.13 depending on XQuery 1.6.12, the artifact
that `check-release-train.sh` was written to prevent. crucible builds phoenixml.dev, so our own
documentation has been rendered by the combination we flagged. This release ends that.

### Breaking, inherited from the engine

`ft:*` and `dbxml:metadata` no longer exist; they are `phx:*`, with `phx` predeclared. A
stylesheet or query using the old names fails at compile time rather than behaving differently.
See `PhoenixmlDb.Xslt` 2.0.0 for the full list.

### Verified

134 tests pass, unchanged from the 2.0.0 pin.

**The rendered site is byte-identical.** Both pipeline stages were run against the same docs
source (`phoenixml-docs` @ `8da51b6`, clean) on each engine and diffed:

| stage | files differing |
|---|---|
| `ParseOnly` — Markdown to intermediate XML | 0 of 116 |
| `TransformOnly` — XML to HTML | 0 of 116 |

The arms were confirmed to differ before trusting that result — an A/B that silently runs one
engine twice produces exactly the same clean diff. Read from each build's `deps.json`:

```
control:  PhoenixmlDb.Xslt/2.0.0  PhoenixmlDb.XQuery/2.0.0
new:      PhoenixmlDb.Xslt/2.1.0  PhoenixmlDb.XQuery/2.1.0
```

So a three-minor-version engine jump changes this site's output by nothing, and that is measured
rather than assumed.

### Also

`check-release-train.sh` compares engine pins against `<EngineTrain>` in
`Directory.Packages.props` rather than crucible's own release version, which could never match.
Before that fix no crucible tag could pass its own gate.

---

## 1.1.74 – 1.1.76 — 2026-09-01

Takes `PhoenixmlDb.Xslt` from **1.5.0** to **1.6.13**. No Crucible source changed;
the engine did.

The heading names a range because the version is the commit count: the commit that
writes these notes changes the version the notes have to name, so the range covers
the pin bump, the notes, and the correction.

The pin was eight minor releases behind. Crucible transforms every page of
phoenixml.dev through this engine, so it is one of the two real-world consumers
that exercise it outside its own test suite — and it was doing that against an
engine from several release trains ago.

1.6.13 carries eleven fixes found by running XSpec's 284-suite corpus against the
engine. Two of them are ones a documentation pipeline is directly exposed to:

- **`xsl:attribute` with a sequence-constructor body escaped its content twice.**
  An attribute built that way containing `&`, `<` or `>` came out wrong while
  staying well-formed, so nothing errored and the damage was only visible when
  something read the value back.
- **A forward-declared global with a namespaced name was evaluated before its
  dependencies.** Node kinds then collapsed: `comment()` and `element()` read as
  documents, `attribute()` as an empty string. Module-structured stylesheets with
  namespaced globals — which describes Crucible's — are exactly the shape that
  hits this.

Also in the engine: unbounded `xs:integer`, correct `namespace-node()` matching,
and named `processing-instruction(target)` types binding the right node kind.

    Crucible.Core.Tests 126 passed, Crucible.Extensions.Tests 8 passed, 0 failed

---

## 1.1.64 – 1.1.73 — 2026-08-03

A pass over the findings from the 2026-08-01 code review. Several of these change
what a build *reports*, and three can fail a build that previously passed — see
"Behaviour changes" below before upgrading a pipeline.

### Fixed

- **Documents that failed to parse were dropped from search and `llms.txt` with no
  warning.** Both generators caught every exception per document and skipped the
  file silently. The failure reached users as a search box that could not find
  pages visibly present on the site, with nothing in the build output to explain
  it. Both now report the file and the reason, and the bare `catch` narrows to the
  exception types actually expected, so anything else surfaces instead of being
  mistaken for a malformed file.

  Also covers the non-throwing path: a well-formed file whose root element was not
  `<document>` was dropped by a bare `continue`, producing the identical symptom
  without an exception ever being raised.

- **The 1.1.63 search-index fix was incomplete.** It decided staleness by comparing
  modification times with a strict `>`, which misses two cases that both ship an
  index short of real pages: a document injected inside the index's timestamp
  granularity *ties* rather than exceeding, and a file copied in with its
  modification time preserved is *older* than the index that predates it. The
  second is the likelier one in practice, since injecting generated pages is the
  documented extension point and copying them is the obvious way to do it.

  Staleness is now a coverage question — documents on disk against entries in the
  index — with the time comparison kept for content changes that leave the count
  unchanged, and ties counted as stale.

- **Plugins with dependencies loaded and then failed on first use.** The loader
  used a bare `AssemblyLoadContext` with no dependency resolution, so any plugin
  with a dependency threw `FileNotFoundException` at the first call into it, deep
  enough to obscure the cause. Resolution now runs through the plugin's
  `.deps.json`, which means **a plugin is a published output folder, not a loose
  `.dll`**.

- **Malformed frontmatter failed the build without naming the file.** A raw
  `YamlException` reported a line number inside the frontmatter block and nothing
  about which document it came from. Errors now carry the document path and a
  document-relative line, with the original diagnostic kept as the inner
  exception, and one bad file is a build error rather than an unattributed stack
  trace that takes the run down.

- **`--strict` did nothing.** It was parsed, stored, and read by nothing, while
  `--help` advertised "Treat warnings as errors" — so a CI pipeline passing it got
  a green build no matter what was reported.

- **`--verbose` did nothing.** Same shape. It now reports the input directory and
  the type it was detected as, the output directory, and the intermediate
  directory.

- **Library code resumed on the caller's synchronization context.**
  `Crucible.Core` used `ConfigureAwait(true)` throughout. Harmless under the CLI
  and ASP.NET Core, neither of which installs a context, but a responsiveness and
  deadlock hazard the first time the library is embedded in WPF, WinForms, or
  MAUI.

### Behaviour changes

- **`--strict` now fails builds.** This is the point of the fix, but a pipeline
  that has been passing `--strict` and going green may start failing. The warnings
  it escalates were always being printed.

- **A malformed closing delimiter is now "missing frontmatter" rather than a
  mangled page.** The terminator was previously any line *starting* with `---`, so
  a `----` rule or a typo ended the block early and leaked the remainder into the
  rendered body. It must now be a line that is exactly `---`, ignoring trailing
  whitespace. Documents relying on the old behaviour will now report an error
  instead of rendering incorrectly.

- **A skipped draft is information, not a warning.** It moved to a new `Messages`
  channel, printed as `info:` and never escalated by `--strict`, because a draft is
  the author's intent rather than a defect — escalating it would make `--strict`
  unusable on any site with work in progress. Anything parsing build output for
  `warning:` lines will no longer see drafts there.

- **`--verbose` keeps the intermediate directory.** A full build parses into a
  temporary directory and deletes it on the way out, so reporting that path and
  then removing it would not have been diagnostics. Under `--verbose` the
  directory is left in place for inspection, and is not cleaned up afterwards.

- **Plugin load contexts are no longer collectible.** They never were unloaded, so
  the flag cost indirection and reduced JIT optimization for a capability nothing
  used. No effect unless a host was relying on plugin assemblies being
  collectible, which nothing in-tree was.

---

## 1.1.63 — 2026-07-31

### Fixed
- **Generated pages added between build stages were missing from site search.**
  `ParseStage` builds `search-index.json`; `TransformStage` only copied it. A
  `--stage TransformOnly` run against a directory the caller had added documents
  to after `--stage ParseOnly` — the documented extension point for generated
  content — therefore shipped a search index that omitted them, silently and
  with no warning.

  phoenixml.dev hit this: its build parses Markdown, generates 137 API reference
  pages into the intermediate directory, then transforms. The site had 249 pages
  and a 112-document search index, so its entire generated API reference was
  unsearchable.

  `TransformStage` now rebuilds the index when any intermediate XML document is
  newer than it. A `Full` build is unaffected — parse writes the index last, so
  nothing is newer and the existing index is copied as before.

### Packaging
- **The package now carries release notes.** `PackageReleaseNotes` was never set,
  so every `crucible.cli` version through 1.1.62 shipped with an empty
  `<releaseNotes>` — nuget.org showed nothing about what changed. CI now extracts
  this file's section for the version being published (`scripts/release-notes.sh`)
  and the pack reads it in.

  Fails closed on the publish path: no matching section, or an empty one, aborts
  the pack rather than releasing without notes. Pull-request builds pack without
  notes, since a PR's commit count is not the version it will land as.

---

## 1.1.48 – 1.1.62 — 2026-07-28 → 2026-07-29

Published across 15 commits (`b743bda` … `e518525`). **1.1.62 is the first
version containing all of the below**; the intermediate versions each carry only
the work committed up to that point.

### Fixed
- **Modern theme: ⌘ K search returned no results, ever.** `search.js` expected
  `{ "documents": [...] }` but `search-index.json` is a top-level array, so lunr
  indexed nothing. It also read a `content` field that has never existed (the
  field is `body`) and ignored `description`/`headings`. Shipped broken in 1.1.45.
- **Both themes: search ignored `base-url`.** The default theme fetched
  `/search-index.json` (broke every subpath deploy — GitHub Pages project sites,
  anything under `/docs/`); the modern theme fetched it document-relative (broke
  on every nested page). Both now resolve against `window.CRUCIBLE_BASE`,
  injected by `page.xslt`. Result links were wrong in the same two ways.

- **Mermaid was included per diagram, and its init script never at all.** The
  runtime `<script>` lived in the per-diagram template, so a page with N
  diagrams pulled the same multi-megabyte CDN bundle N times, while the
  `mermaid-init.js` emitted by `Crucible.Extensions` was referenced by neither
  theme. Both themes now include the runtime and the init script exactly once
  per page, and only when the page actually has a diagram. The CDN URL is
  pinned to `mermaid@11.6.0` with an SRI hash; init drives `mermaid.run()`
  explicitly instead of relying on `startOnLoad` timing, and follows dark mode.
- **Prism could not highlight most documented languages.** The bundled build was
  core-only (markup, css, clike, javascript, json, python) — `csharp`, `bash`,
  `yaml`, `sql`, `typescript`, `powershell`, `docker`, `diff` and `markdown`
  all rendered unhighlighted. Rebuilt on Prism 1.30.0 with those grammars, plus
  `xslt`/`xsl` aliased to markup. Slightly smaller than the old bundle.
- **Packaging: `Themes/ThemeLoader.cs` shipped inside the published tool.** The
  `Themes/**/*` content glob swept up the C# source next to the theme folders.
  Now excludes `*.cs` and `*.md`.
- `ThemeLoader` gives a clear error naming the missing file when pointed at a
  directory that is not a theme, instead of failing inside `File.ReadAllText`.
- **Section landing pages were missing from `sitemap.xml`.** `SiteManifestBuilder`
  treats a subdirectory's `index.md` as section metadata and omits it from the
  manifest as a page — correct for navigation, but the sitemap is generated from
  that same manifest, so those pages were rendered, published, and invisible to
  crawlers. On a 112-page site that was 15 pages. `<section>` now carries an
  `index-path` attribute and the sitemap lists it.
- **URL construction is defined once.** Nav links, `canonical`/`og:url` and
  sitemap `<loc>` each built URLs inline, and `search.js` built its own in
  JavaScript. They are now all `c:page-url` from `Themes/_base/urls.xslt`
  (mirrored in `search.js`, pinned together by `LinkFormatTests`). URLs are
  extensionless and a trailing `index` segment collapses to its directory, so a
  landing page and the directory it indexes share one canonical URL:
  `guides/index` → `<base>guides/`.

- **Modern theme: code blocks rendered in a different font than inline code.**
  `prism.css` shipped base rules for `code[class*=language-]`, whose attribute
  selector outranked the theme's plain `code` rule — so code blocks used
  Prism's `Consolas, Monaco, …` stack at `line-height: 1.5`, while inline code
  used `--font-mono` at `1.6`. `prism.css` is now reduced to `.token.*` colors
  only, leaving `style.css` the single owner of code-block typography;
  `tab-size: 4` moved to `figure.code pre`, where the theme owns it.

  **Visible change:** code blocks now render in the theme's mono font at the
  theme's line height. No token rules were removed, so syntax colors are
  unchanged.

### Changed
- **Analytics is now opt-in and config-driven.** The modern theme hardcoded the
  Endpoint Systems GA4 property (`G-FSCPKZ7RES`) in 1.1.47, so every site built
  with `-t modern` reported traffic into it. Generated sites now emit no
  tracking unless `analytics.ga4` is set in `crucible.yaml`:
  ```yaml
  analytics:
    ga4: G-XXXXXXXXXX
  ```
  Supported by both built-in themes. `TransformStage.ExecuteAsync` takes a new
  optional `analytics` parameter before `ct`.
- **Shared theme XSLT.** `default/page.xslt` and `modern/page.xslt` duplicated
  ~140 lines of body-element templates, and their sitemaps were byte-identical.
  Both now `xsl:import` `Themes/_base/elements.xslt` and `_base/sitemap.xslt`;
  the modern theme overrides only `code-block` and `table`. Generated HTML is
  byte-for-byte unchanged. See `Themes/README.md`.
- **lunr is vendored, not fetched from a CDN.** Both themes loaded
  `https://unpkg.com/lunr/lunr.js` — unpinned, no SRI, and the sole dependency
  of search. Now served from the site as `js/lunr.js` (lunr 2.3.9), so search
  works offline and under a strict CSP.
- **The page stylesheet is compiled once per build**, not once per page.
  Measured on a 100-page site with the modern theme: ~4830ms → ~2970ms
  (~39%). Output is byte-identical.
- **Built-in theme names are validated.** A `--theme`/`theme:` value containing
  a path separator or `..`, or starting with `_`, is no longer resolved as a
  built-in name, so it cannot escape `Themes/` or select the shared `_base`
  fragment. Explicit directory paths are unaffected.
- Removed `default/navigation.xslt` — dead since it was written (nothing
  imported it) and drifted out of sync with the nav templates actually in use.
- The modern theme's `.nav-section.open` class, computed by `page.xslt` but
  styled by no rule, now highlights the section containing the current page.

### Dependencies
- `PhoenixmlDb.Xslt` `1.1.0.21` → `1.5.0` (no API changes required)
- `Markdig` `1.1.2` → `1.3.2`
- `YamlDotNet` `16.3.0` → `18.1.0`
- `Microsoft.NET.Test.Sdk` `17.12.0` → `18.8.1`
- `coverlet.collector` `8.0.1` → `10.0.1`
- `FluentAssertions` held at `6.12.2` — 7.x/8.x moved to the Xceed license
  (paid for commercial use); 6.12.2 is the last MIT release.

### NuGet
- **`crucible.cli` is now the only published package.** `Crucible.Core` and
  `Crucible.Extensions` are `IsPackable=false`; both ship *inside* the tool,
  which `PackAsTool` builds from the full publish output.

  `crucible.extensions` was published from `1.0.0` through `1.1.47` and **every
  one of those versions is unrestorable**. Its `ProjectReference` to
  `Crucible.Core` became a hard NuGet dependency on a package CI never packed:

  ```
  error: NU1101: Unable to find package Crucible.Core.
  error: Package 'crucible.extensions' is incompatible with 'all' frameworks
  ```

  `crucible.cli` was never affected. Download counts across those versions are
  flat (~100 each) despite being impossible to install, which is mirror and
  scanner traffic rather than consumers — no evidence anything used it as a
  library.

  Publishing the libraries properly would mean committing to a public API
  surface, and for `Crucible.Core` also shipping `Themes/` as package content,
  since `ThemeLoader` resolves built-in themes from `AppContext.BaseDirectory`.
  That is a deliberate decision to make later, not a side effect of fixing a
  broken dependency. A CI guard fails the build if anything other than
  `crucible.cli` appears in the pack output.

  The stale `crucible.extensions` versions remain listed on nuget.org; unlisting
  them is a separate manual step.

### CI / publish flow
- **Switched to NuGet trusted publishing.** The publish job now exchanges a
  GitHub OIDC token for an API key valid for one hour, via `NuGet/login@v1`,
  instead of the long-lived `NUGET_API_KEY` secret.

  That secret stopped working roughly 90 days after the last release, with no
  warning: every push returned `403 (The specified API key is invalid, has
  expired, or does not have permission…)`, including for the long-existing
  `crucible.cli`. Short-lived credentials remove key expiry as a release
  blocker, and there is no standing secret to leak.

  Requires a trusted publishing policy on nuget.org matching repository owner
  `phoenixmldb`, repository `crucible`, workflow file `ci.yml`, no environment.
  **Renaming this workflow file breaks the policy.** The nuget.org profile name
  is the `NUGET_USER` repository variable — a variable rather than a secret,
  since it is public and correcting it should not need a commit.

---

## 1.1.47 — 2026-04-28

Published 02:32 UTC (`86b1c3f`).

### Added
- **Modern theme: Google Analytics 4 tag.** A hardcoded `G-FSCPKZ7RES` gtag
  snippet in `modern/page.xslt`, added for phoenixml.dev.

  This was the only change in the release; the packaged payload differs from
  1.1.46 by exactly those eight lines. It was intentional at the time ("only one
  site uses this theme today") but meant every site built with `-t modern`
  reported into the Endpoint Systems property. Replaced by opt-in
  `analytics.ga4` configuration in 1.1.49.

---

## 1.1.46 — 2026-04-28

Published 00:58 UTC (`5d5d07a`). **No functional change.**

A documentation-only commit syncing `RELEASES.md` with the 1.1.45 publish.
Because CI publishes on every push to `main`, it produced a NuGet release whose
payload is byte-identical to 1.1.45 apart from version stamping — the shipped
`Themes/` tree diffs clean against 1.1.45.

Nothing to upgrade for. Noted so the version sequence has no unexplained holes.

---

## 1.1.45 — 2026-04-28

First public release of the **modern theme** — a cursor.com/docs-style three-column layout for documentation sites.

### Added
- **Modern theme** (built-in, opt-in via `theme: modern` in `crucible.yaml`):
  - Three-column layout: sidebar nav, content, right-side TOC
  - Dark-mode toggle with `localStorage` persistence
  - ⌘ K command-palette search overlay
  - Scroll-spy active-section highlighting in the right TOC
  - Copy-to-clipboard button on code blocks
  - Bundled Prism.js (v1.29.0, "Tomorrow" palette) for syntax highlighting
  - Mobile nav-drawer toggle
- **Parser:** `toc: false` frontmatter flag to opt out of right-side TOC per page
- **Parser:** filename extraction from fenced code-block info string (e.g. ` ```ts:src/foo.ts `)
- **ThemeLoader:** built-in theme name resolution — `theme: default` and `theme: modern` resolve without a path

### Changed
- `PhoenixmlDb.Xslt` bumped to `1.1.0.21`
- `coverlet.collector` bumped to `8.0.1`
- CI version scheme: `1.0.${commit_count}` → `1.1.${commit_count}` to align with semver intent

### Fixed
- Default theme footer emitted invalid XML attributes (`noreferrer noopener` as boolean attrs); now correctly uses `rel="noopener noreferrer"`. This unblocks `Crucible.Core.Tests.Pipeline.{TransformStageTests,EndToEndTests}` which had been failing CI since 2026-03-31.

### NuGet
- `crucible.cli` — `1.0.0` → `1.1.45`. Note: the `52d60f7` rename to package id `crucible` was reverted in `a552432` because `crucible` is owned by an unrelated publisher (PrimS) on NuGet. Tool command name remains `crucible` for end users.
- `crucible.extensions` — `1.0.0` → `1.1.45`. (Also includes `1.1.44` from a prior partial publish.)

### CI / publish flow
- Migrated from NuGet trusted-publisher auth to API-key auth (`NUGET_API_KEY` GitHub secret). Trusted-publisher policy matching had been a recurring deployment obstacle (creator-vs-owner mismatch).
- Removed `id-token: write` permission from publish job (no longer needed).

### Known issues
- Default theme has not been re-validated against all 100+ pages of phoenixml.dev since the footer fix; spot-check before relying on it.

---

## 1.0.0 / 0.1.0-alpha — pre-2026-04

Pre-release history not tracked here. Highlights: initial scaffold (`crucible`, `crucible.extensions`, `crucible.core`), CI on GitHub Actions, NuGet trusted-publisher publish flow, package id rename `crucible.cli` → `crucible`.
