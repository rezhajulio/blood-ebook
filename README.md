# blood-ebook

Read EPUB and CBZ books from Blood. This is the parsing, search and CFI part
of what epub.js does for JavaScript, with no renderer and no UI. You pass in a
book's bytes and get plain structs back: metadata, contents, landmarks, printed
pages, chapters and resources. It also searches the text, finds saved passages
again, computes regular locations, reads EPUB CFI place names and undoes
embedded-font obfuscation.

The package is called `ebook`, so you call `ebook.book.open`. It depends only
on Blood's own `zip` and `xml` packages and asks for no host capabilities
(`caps: []`).

> ## ⚠ PRE-ALPHA: NO API COMPATIBILITY GUARANTEE
>
> This package follows Blood, which is pre-alpha. The API may change
> at any time, including in 0.x releases, and no API compatibility is
> guaranteed before Blood 1.0.

Blood's own repository has an
[`epub`](https://github.com/anomalyco/blood/tree/dev/pkg/epub) package, a
container reader and writer, added in the 0.0.29 release. This library
covers the reading side: search, CFI, locations, font deobfuscation and CBZ.
It started inside Lembar on 29 December 2026, before that package was merged
on 30 December.

It powers https://lembar.rezhajul.io.

## Requirements

- Blood 0.0.30.
- Blood's `zip` and `xml` packages follow the consumer's compiler tag;
  only 0.0.30 has been tested.

## Install

```sh
blood pkg add github:rezhajulio/blood-ebook@v0.2.0 --name ebook
```

`--name` is required: the repository name differs from the package name.

Or declare the dependency in a manifest:

```blood
Dep { name: "ebook", source: .Git { url: "https://github.com/rezhajulio/blood-ebook.git", tag: "v0.2.0" }, caps: [] }
```

Then run `blood pkg lock`; the lockfile pins the commit and content hash.

## Quickstart

<!-- quickstart:begin -->
```blood
namespace quickstart

pub fn main() -> u8 needs { std.sys.Env, std.sys.Fs, std.sys.Stdio } fails { std.sys.IoError } {
    let args = std.os.args()
    if args.len() != 2 {
        std.sys.Stdio.eprintln("usage: quickstart <book.epub> <query>")
        return 1
    }
    let data = std.sys.Fs.read(args[0])?
    let book = ebook.book.open_index(data)
    if !book.ok {
        std.sys.Stdio.eprintln(book.error)
        return 1
    }
    std.sys.Stdio.write_out("title: ${book.title}\n")?
    std.sys.Stdio.write_out("author: ${book.author}\n")?
    std.sys.Stdio.write_out("language: ${book.language}\n")?
    for i in 0..book.chapters.len() {
        let chapter = book.chapters[i]
        let label = if chapter.title.is_empty() { chapter.href } else { chapter.title }
        std.sys.Stdio.write_out("chapter $i: $label\n")?
    }
    let reply = ebook.search.in_book(data, args[1], 5)
    if !reply.ok {
        std.sys.Stdio.eprintln(reply.error)
        return 1
    }
    std.sys.Stdio.write_out("hits for ${args[1]}: ${reply.total}\n")?
    for i in 0..reply.results.len() {
        let hit = reply.results[i]
        std.sys.Stdio.write_out("  $i: chapter ${hit.chapter}: ${hit.r#match}\n")?
    }
    0
}
```
<!-- quickstart:end -->

Run it from the repo root:

```sh
blood run quickstart.main -- examples/quickstart/sample.epub garden
```

Fetching many chapters or resources from one book? Parse it once and
fetch from the handle instead of handing the bytes back every time:

```blood
let parsed = ebook.book.parse_book(data)
if parsed.book.ok {
    let chapter = parsed.chapter(0)
    let cover = parsed.resource(parsed.book.cover)
}
```

To use the code in your own project, change its `namespace` line to your
package name.

## Public API

Every entry point takes the whole book as bytes (`[u8]`) and answers a
struct whose `ok` is false, with a short `error` word, when the book cannot
be read. The error words are `"not_a_book"`, `"locked"`, and `"not_found"`
(`"no_chapter"` from `search.anchor`, `"cfi"` from `locations.locate` and
`cfi.reply`, `"unknown_kind"` from `book.raw_entry`). Nothing here touches
the filesystem, the network, or a clock.

### `ebook.book`: opening a book

| Function | Signature | Notes |
| --- | --- | --- |
| `open` | `pub fn open(data: [u8]) -> Book` | Full open: `open_with(data, Options { resources: true, words: true })`. |
| `open_with` | `pub fn open_with(data: [u8], options: Options) -> Book` | `options.resources` reads images, styles, and fonts (as base64, scrambled fonts unscrambled). `options.words` counts each chapter's words. `search.in_book` and `locations` open with both off. |
| `open_index` | `pub fn open_index(data: [u8]) -> Book` | Light open: everything `open` answers except chapter XHTML and resource bytes (CBZ page XHTML is generated, so it is still filled in). Chapters carry href, title, linear, word count, CFI, and narration; resources carry path, media type, and size. Fetch the rest with `chapter_at` and `resource_at`. |
| `chapter_at` | `pub fn chapter_at(data: [u8], index: u64) -> ChapterReply` | One chapter's XHTML by its index in the chapters list an `open` or `open_index` answered with. Chapter numbers are the same in every open mode. Answers `error: "not_found"` when there is no such chapter. |
| `resource_at` | `pub fn resource_at(data: [u8], path: str) -> ResourceReply` | One resource's bytes by path, base64, a scrambled font already unscrambled. Capped per kind (see Known limits); no 32 MiB ceiling here. Answers `error: "not_found"` when the path is not a listed resource. |
| `parse_book` | `pub fn parse_book(data: [u8]) -> ParsedBook` | Parse once into a handle for repeated fetches. `parsed.book` is the light index `open_index` answers with; `parsed.chapter(index)` and `parsed.resource(path)` answer what `chapter_at` and `resource_at` answer for the same bytes, without re-reading the container, package document, contents, or encryption file. One malformed case differs: a spine naming chapters, none of which is in the archive (missing or empty), is `"not_a_book"` here, as in `open_index`, and handle fetches answer `"not_a_book"` too, where `chapter_at` answers `"not_found"` and `resource_at` can still fetch a resource that is present, because neither single fetch asks whether any chapter is. The handle copies the archive (its compressed entries, roughly the book file's size), so while the caller still holds the book's bytes, peak memory is roughly twice the book file's size; in a WebAssembly build both copies live in the wasm heap, so they count against its memory ceiling. Drop the bytes, or the handle when the book closes, to give one copy back. A failed parse keeps no archive copy. |
| `raw_entry` | `pub fn raw_entry(data: [u8], req: RawEntryRequest) -> RawEntryReply` | One already-known ZIP entry, read directly without re-parsing the book's contents. When `encryption.xml` declares a font scramble, the container and package document are read for the lock check. Refuses DRM-locked archives (`"locked"`) before reading any entry. `req.kind` is `"chapter"` (text decoded under the 64 MiB chapter cap; `text` set, `data` empty) or `"resource"` (bytes as base64 in `data`, unscrambled when `req.scheme` is `"idpf"` or `"adobe"` using `req.identifier`; the media type is taken from `req.media_type`, inferred from `req.path` / `req.scheme` when empty). Any other `kind` answers `"unknown_kind"`. Its lock check is the same one `open` applies, manifest media types included. |

`Options` has two fields: `pub resources: bool` and `pub words: bool`.

`Book` fields: `ok: bool`, `error: str`, `title`, `author`, `language`,
`description`, `publisher`, `identifier`, `isbn`, `rights`, `published`,
`modified`, `layout`, `direction`, `viewport`, `orientation`, `flow`,
`spread`, `cover` (all `str`), `toc: Vec<TocItem>`, `landmarks:
Vec<Landmark>`, `page_list: Vec<PageMark>`, `narration_class: str`,
`chapters: Vec<Chapter>`, `resources: Vec<Resource>`,
`total_words: u64`, `scrambled: Vec<ScrambledFont>`.

- `TocItem`: `label`, `href`, `depth: u64`.
- `Landmark`: `kind`, `label`, `href`. `kind` is the book's own word for
  it (bodymatter, cover, toc, index, ...).
- `PageMark`: `label`, `href`. One printed page: the number as printed,
  and where it starts.
- `Chapter`: `href`, `title`, `html`, `linear: bool`, `words: u64`,
  `cfi`, `narration: Vec<NarrationCue>`. `html` is empty in `open_index`, except for CBZ.
- `NarrationCue`: `text_href`, `fragment`, `audio`, `begin_ms: u64`,
  `end_ms: u64`. One spoken piece of a chapter that carries its own
  narration: the words it speaks (a place in the chapter) and the sound
  of them, `begin_ms` to `end_ms` in its audio file. An end of 0 means
  the book did not say where the piece stops. `narration_class` on
  `Book` is the name the book gives the words being spoken; empty when
  it names none.
- `Resource`: `path`, `media_type`, `data` (base64; empty in `open_index`),
  `size: u64`.
- `ScrambledFont`: `path`, `scheme`.
- `ChapterReply`: `ok`, `error`, `chapter: Chapter`.
- `ResourceReply`: `ok`, `error`, `resource: Resource`.
- `RawEntryReply`: `ok`, `error`, `text`, `data`, `size: u64`.
- `RawEntryRequest`: `path`, `kind`, `media_type`, `scheme`, `identifier`.
- `ParsedBook`: `book: Book`, plus `chapter(index) -> ChapterReply` and
  `resource(path) -> ResourceReply` methods.

### `ebook.search`: finding words

| Function | Signature | Notes |
| --- | --- | --- |
| `in_book` | `pub fn in_book(data: [u8], query: str, limit: u64) -> Reply` | Every occurrence of a phrase, with capitals and accents folded away. Each `Hit` has its chapter, chapter title, occurrence, the words around it (`before` / `after`, about 60 characters each), its paragraph, and its place as a CFI point and range. `limit` caps the hits kept (0 means 100); `total` counts them all. An empty query answers `ok` with `total: 0`. |
| `anchor` | `pub fn anchor(data: [u8], chapter_index: u64, quotes: Vec<str>, paras: Vec<u64>) -> AnchorsReply` | Which occurrence each saved passage is in one chapter: the one nearest its paragraph hint. `paras[i]` is the hint for `quotes[i]` (a hint past the end of `paras` counts as 0). Each found `Anchor` gives the words it was made on exactly, with its CFI point and range and the words around it. A quote not found in the chapter answers `found: false`. A bad chapter answers `ok: false` with `error: "no_chapter"` (or the book's own error). |

`Hit`: `chapter: u64`, `chapter_title`, `occurrence: u64`, `before`,
`match`, `after`, `para: u64`, `cfi`, `cfi_range`. `Reply`: `ok`, `error`,
`total: u64`, `results: Vec<Hit>`. `Anchor`: `found: bool`,
`occurrence: u64`, `occurrences: u64`, `para: u64`, `cfi`, `cfi_range`,
`before`, `after`. `AnchorsReply`: `ok`, `error`, `anchors: Vec<Anchor>`.

### `ebook.locations`: percent and place

| Function | Signature | Notes |
| --- | --- | --- |
| `list` | `pub fn list(data: [u8]) -> Reply` | The book's regular places: one every 1500 characters of shown text (whitespace collapsed, chapter by chapter in reading order), each with its CFI, chapter, character count, and percent in hundredths (`percent_bp`, 0..10000). First place is 0%, last is 100% (a book with no text has one place, at 0%). |
| `locate` | `pub fn locate(data: [u8], percent_bp: u64, name: str) -> LocateReply` | A percent (hundredths, 0..10000; values above 10000 are clamped to 10000) becomes the exact place; a non-empty place name becomes its percent. A name that does not belong to the book is refused with `error: "cfi"`. |

`Location`: `cfi`, `chapter: u64`, `chars: u64`, `percent_bp: u64`.
`Reply`: `ok`, `error`, `total_chars: u64`, `step_chars: u64` (always
1500), `locations: Vec<Location>`. `LocateReply`: `ok`, `error`, `cfi`,
`chapter: u64`, `chars: u64`, `total_chars: u64`, `percent_bp: u64`.

### `ebook.cfi`: naming a place

| Function | Signature | Notes |
| --- | --- | --- |
| `parse` | `pub fn parse(s: str) -> Cfi` | Parse `epubcfi(...)`, point or range; `ok` is false for anything malformed. Input is 10..4096 bytes; step numbers are at most 1,000,000,000, with no leading zero unless the number is zero. Temporal (`~`) and spatial (`@`) offsets are refused. |
| `compare` | `pub fn compare(a: Cfi, b: Cfi) -> i64` | Document order: -1, 0, or 1. Ids and the indirection mark do not move a place. |
| `text` | `pub fn text(cfi: Cfi) -> str` | The canonical spelling of a parsed place name. |
| `point_text` | `pub fn point_text(point: Point) -> str` | The canonical spelling of one end. |
| `range_text` | `pub fn range_text(start: Point, end: Point) -> str` | The range spelling: the path both ends share, then each end relative to it. Answers `""` when the ends share no path. |
| `reply` | `pub fn reply(name: str, other: str) -> Reply` | Validity, canonical spelling, both ends, and the order against another name, in one answer. An empty `other` skips the comparison (`other_valid: false`, `order: 0`). |
| `strip_assertions` | `pub fn strip_assertions(path: str) -> str` | A path with its bracketed ids out. |

`Cfi`: `ok: bool`, `is_range: bool`, `start: Point`, `end: Point`.
`Point`: `steps: Vec<Step>`, `offset: u64`, `has_offset: bool`,
`assertion: str`. `Step`: `index: u64`, `id: str`, `indirect: bool`,
`params: str`. `Reply`: `ok`, `error`, `valid: bool`, `is_range: bool`,
`canonical`, `start`, `end`, `order: i64`, `other_valid: bool`.

### `ebook.fonts`: scrambled embedded fonts

| Function | Signature | Notes |
| --- | --- | --- |
| `parse_scrambled` | `pub fn parse_scrambled(source: str) -> (Vec<Scrambled>, bool)` | Read `encryption.xml`: the scrambled entries, and whether every entry is a font scramble that can be undone. The second answer is false when any entry is not an undoable font scramble (a real lock). A well-formed empty `<encryption/>` answers an empty list and true. |
| `unscramble` | `pub fn unscramble(bytes: Vec<u8>, scheme: str, identifier: str) -> Vec<u8>` | Undo the `"idpf"` scramble (SHA-1 of the identifier with spaces, tabs, CR and LF removed, first 1040 bytes) or the `"adobe"` scramble (the identifier's UUID bytes, first 1024 bytes; the MD5 of the identifier when it is not a UUID). Any other scheme name is read as the Adobe one. |
| `is_font_type` | `pub fn is_font_type(media_type: str) -> bool` | Whether a media type names a font: `font/ttf`, `font/otf`, `font/woff`, `font/woff2`, `font/sfnt`, `font/collection`, or the older `application/` names (`font-woff`, `font-woff2`, `font-sfnt`, `vnd.ms-opentype`, `x-font-ttf`, `x-font-truetype`, `x-font-otf`, `x-font-opentype`, `x-font-woff`). Parameters are stripped; case is ignored. |

`Scrambled`: `path`, `scheme` (`"idpf"` or `"adobe"`).

Most reply structs derive `std.Json`, so a host can hand them straight to
a shell as JSON, but nothing in the package requires it.

### Not API: `ebook.internal`

`ebook.internal` is shared plumbing for the package (XML event scanning,
chapter text, CFI point arithmetic). The items the package's other
namespaces use are public only because Blood keeps `priv` inside one
namespace, and a fetched package cannot depend on a sibling package by
path, so the plumbing cannot move behind a package boundary either.
Anything only the plumbing file itself uses is `priv`. Consumers can
still reach the public items of `ebook.internal`, but the namespace is
not API, may change without notice, and must not be relied on.

The books the tests share live in a separate test-only package
(`testsupport/`, wired through `test_deps`); fetched packages do not
fetch `test_deps`, so consumers never see it.

## Known limits

- DRM is not opened. An `encryption.xml` naming anything but a font
  scramble answers `error: "locked"`. So do an unreadable or non-UTF-8 /
  non-UTF-16 `encryption.xml`, and a scramble that names a manifest item
  that does not declare a font media type.
- Only IDPF and Adobe font obfuscation is undone. Any other
  `EncryptionMethod` is a lock.
- With multiple renditions, the first package rootfile wins. The
  container scan takes the first `rootfile` whose `media-type` is empty
  or `application/oebps-package+xml`; if none says so, it falls back to
  the first `rootfile`. Other renditions are ignored.
- Whole-archive ceilings (from `zip.Options`): at most 65,536 entries,
  2,147,483,648 bytes (2 GiB) of archive, 536,870,912 bytes (512 MiB)
  per entry, 1,073,741,824 bytes (1 GiB) inflated in total, and
  536,870,912 bytes per inflate.
- Text entries (container, package document, nav, contents,
  `encryption.xml`) stop at 32 MiB (33,554,432 bytes). Past that, the
  entry reads as absent.
- A chapter stops at 64 MiB (67,108,864 bytes). In a full `open`, all
  chapter and resource bytes together share a 256 MiB (268,435,456
  byte) budget.
- Resources in `open` are capped per kind and never past 32 MiB:
  styles (`text/css`) at 16 MiB (16,777,216 bytes), fonts at 64 MiB
  (67,108,864 bytes), anything else at 512 MiB. The 32 MiB ceiling
  applies in `open` regardless. `resource_at` and `raw_entry` (kind
  `"resource"`) use the per-kind cap without the 32 MiB ceiling (64 MiB
  per page for CBZ). For archives with no `container.xml` (CBZ),
  `raw_entry` clamps any cap above 64 MiB to 64 MiB.
- Collections are capped: at most 200 landmarks, 20,000 printed pages,
  and 20,000 narration cues per chapter.
- CFI names are capped at 4096 bytes and step numbers at
  1,000,000,000. Temporal (`~`) and spatial (`@`) offsets are refused,
  as are `:offset` on an element step, a step after an odd (text) step,
  and an odd first step.
- A ZIP with no `META-INF/container.xml` is read as a CBZ: at most
  2,000 image pages (`.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`,
  `.avif`, `.bmp`), sorted in natural path order, each page a
  synthetic chapter with href `.ebook-cbz-page-NNNN.xhtml` and no
  words or narration. Hidden (dot), `__MACOSX`, `..`, and backslash
  entries are skipped. Metadata comes from `comicinfo.xml` at the root
  or one folder deep, capped at 1 MiB (1,048,576 bytes); a missing
  title falls back to series (with ` #<number>` when there is one), then
  folder, then `"Comic"`; `Manga` of `yes` or `yesandrighttoleft`, in any
  case, gives `direction: "rtl"`. Each page
  is capped at 64 MiB; in a full `open`, pages are also limited to
  32 MiB each and share the 256 MiB budget. CBZ books report empty
  `identifier`, `isbn`, `rights`, `published`, `modified`, and
  `scrambled`, `total_words: 0`, and `layout: "fixed"`.

## Versioning

0.x may change at any time, including breaking changes. Breaking
changes are recorded in `CHANGELOG.md`.

## Credit

Written by Rezha Julio.

## License

[MITNC-1.1](LICENSE) (MIT + No Capture,
`LicenseRef-MITNC-1.1`), Copyright (c) 2026 Rezha Julio. It is
source-available, not OSI open source: MIT-style rights, including
commercial use, for everyone except an "Excluded Party" as Section 2 of
the license defines it (certain AI developers). The
[LICENSE](LICENSE) text is what binds; upstream:
https://github.com/the-shop/mitnc.
