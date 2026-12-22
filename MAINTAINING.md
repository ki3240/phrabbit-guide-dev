# Maintaining versioned manuals

- Root locale pages and `/versions/4.4.0/<locale>.html` include the same source
  from `_includes/manuals/4.4.0/`. Edit that source once for the current guide.
- `_includes/manuals/4.3.0/` with `versions/4.3.0/`, and the same pair for 4.2.0,
  preserve those manuals and their screenshots.
- `_includes/manuals/4.1.0/` and `versions/4.1.0/` are the released 4.1.0 manual
  (published `e63d51f`); leave them unchanged.
- `versions/4.0.0/` preserves the five released locale sources and their 46
  referenced screenshots byte-for-byte from commit `45d90b7`. Its page version
  comes from `_config.yml` defaults, so the original front matter stays intact.
- `_data/guide_versions.yml` controls selection order and the current guide.
  `_data/guide_ui.json` localizes the current/past version labels.
- Dev shows the final publication display: the current guide is labeled
  “Published” and older guides “Previous version”. There is no preview status
  or preview notice; publication timing is controlled by which remote is used.
- 4.2.0 and later have eight languages: the original five plus `es` (Latin America),
  `vi` and `pt-BR` (added 2026-11-12, `79df2f7`). A version entry in
  `_data/guide_versions.yml` lists its `languages`; an entry without the key
  means the original five. The language menu shows only the version's
  languages, and the version menu falls back to `en` for a version that lacks
  the page's language. The new pages name buttons by the app's own strings
  for that locale (`Localizable.xcstrings`) and reuse the shared English
  screenshots, saying so in the note at the top.
- The 4.4.0 guide (whole-file repeat on audio, section 4-4) is prepared for
  `dev/main`. Publish it to `origin/main` once Phrabbit 4.4.0 is on sale and
  publication is authorized. Phrabbit 4.3.1 had no guide of its own.
- The public 4.3.0 guide was released on 2026-12-10 (`ab174fc`, with the X
  footer link `411d3fb`), the day Phrabbit 4.3.0 went on sale; 4.2.0 was
  released on 2026-11-12 (`51bc624`). Preview the
  matching guide on `dev/main` and publish it to `origin/main` after the app
  version is released and publication is authorized. Existing Support URLs
  point to the current guide, and versioned URLs remain available.
- For the next guide version, add its include sources, wrapper pages and
  version-local images, point root wrappers at it, and add its version entry.
  Retain the previous version's source and assets. Bug-fix-only releases with
  unchanged usage do not require a separate manual.
- Verify every supported language on root and versioned URLs, version/language links,
  images, section anchors, search, mobile contents, light and dark appearance.
  The existing `privacy-policy.html` remains the current policy for all versions.
