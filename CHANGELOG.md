# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2027-01-02

### Added

- `book.parse_book` parses a book once into a `ParsedBook` handle;
  `parsed.chapter(index)` and `parsed.resource(path)` then answer
  exactly what `chapter_at` and `resource_at` answer, without
  re-reading the container, package document, contents, or
  encryption file on every fetch. On a synthetic 400-chapter book,
  9,000 fetches drop from about 37 s to about 0.03 s after a
  one-time parse of about 0.06 s. The handle copies the archive
  (its compressed entries, roughly the book file's size), so
  while the caller still holds the book's bytes, peak memory is
  roughly twice the book file's size, both copies in the wasm
  heap in a WebAssembly build. The byte-at-a-time functions are
  unchanged.

### Changed

- The shared test books move to a test-only package wired through
  `test_deps`, which fetched packages do not fetch, so
  `ebook.testsupport` no longer reaches consumers. Plumbing in
  `ebook.internal` that only its own file uses is now `priv`; the
  rest stays public because Blood keeps `priv` inside one namespace
  and a fetched package cannot depend on a sibling package by path.
  It remains not API and may change without notice.

- Breaking: synthetic CBZ chapter hrefs are now
  `.ebook-cbz-page-NNNN.xhtml`, was `.lembar-cbz-page-NNNN.xhtml`.
  The old name carried one consumer's application name in this
  package's public API. Consumers matching the prefix must update;
  the anti-spoofing `raw_entry` rejection follows the new prefix.
  The other half: a real archive entry named `.lembar-cbz-*` was
  rejected as a chapter before and is now an ordinary entry that
  `raw_entry` will read.

### Fixed

- `raw_entry` now applies the same manifest font-type lock check
  as `open`: a font scramble naming a non-font, or a path the
  manifest does not declare, locks the whole book on both paths.
  Before, `raw_entry` could return entries from a book `open`
  refused as locked.
- The CBZ full-open page limit no longer hides its fixed 32 MiB
  value behind a conditional that could never pick the other
  branch. Behavior is unchanged.

## [0.1.2] - 2027-01-02

### Fixed

- Blood 0.0.30's `pkg/zip` validates entry paths by default and
  refused the whole archive over one hostile name, so a CBZ with a
  `../` or backslash entry beside honest `./page1.png` pages read
  as `not_a_book`. Books are read in memory and never extracted,
  so path validation is off and hostile names are skipped one
  entry at a time, as before. Drive-prefix segments (`C:`) are
  now rejected by the CBZ path normalizer too.
- Toolchain pin, lockfile, and CI move to Blood 0.0.30.

## [0.1.1] - 2026-12-31

### Fixed

- A chapter nested thousands of elements deep no longer stalls the
  caller: XML scanning stops at 512 levels and keeps what it read.
- Contents lists (EPUB navigation and NCX) stop at 20,000 entries,
  as page lists already did.

## [0.1.0] - 2026-12-31

### Added

- Initial public release. Pre-alpha: no API compatibility is
  guaranteed before Blood 1.0, and 0.x releases may change at any
  time, including breaking changes.
- `ebook.book`: open EPUBs from bytes (`open`, `open_with`,
  `open_index`, `chapter_at`, `resource_at`) and read one raw ZIP
  entry directly (`raw_entry`). DRM-locked books are refused.
- `ebook.book` covers metadata, contents, landmarks, printed pages,
  chapters with narration, resources, and CBZ archives (ZIPs without
  a container).
- `ebook.search`: full-text search (`in_book`) and passage
  anchoring (`anchor`), case- and accent-insensitive.
- `ebook.locations`: regular places every 1500 characters
  (`list`) and percent-to-place / place-to-percent conversion
  (`locate`).
- `ebook.cfi`: parse, compare, and spell EPUB CFI place names,
  including ranges; temporal and spatial offsets are refused.
- `ebook.fonts`: read `encryption.xml` (`parse_scrambled`) and
  undo IDPF and Adobe font scrambles (`unscramble`).

[0.2.0]: https://github.com/rezhajulio/blood-ebook/releases/tag/v0.2.0
[0.1.2]: https://github.com/rezhajulio/blood-ebook/releases/tag/v0.1.2
[0.1.1]: https://github.com/rezhajulio/blood-ebook/releases/tag/v0.1.1
[0.1.0]: https://github.com/rezhajulio/blood-ebook/releases/tag/v0.1.0
