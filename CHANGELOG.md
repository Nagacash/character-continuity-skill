# Changelog

## 0.2.0 — 2026-08-10

### Added
- **Text-only pipeline guidance** (`SKILL.md`). Some tools expose no image input at
  all. The skill now states plainly which parts of the method survive that
  (identity block, casting, continuity sheet, audit script), which do not
  (canon frame, turnarounds, setup frames, chaining), and what to do instead —
  candidate selection, fewer and longer shots, and staging around the failure
  surface. Raised by an independent reviewer installing the skill against a
  text-to-video MCP.
- README now flags the image-input assumption before the method rather than
  after it.
- Reference clip and mid-clip drift audit added to the README evidence section.

### Fixed
- `contact-sheet.sh`: the ffmpeg fallback emitted nothing unless it received
  exactly `cols × rows` frames. Short sets now pad to fill the grid.
- `contact-sheet.sh`: inputs are re-encoded rather than copied. JPEGs carrying a
  `.png` extension are common and previously broke the decode.
- `contact-sheet.sh`: all tiles are normalised to one canvas size. Mixed input
  dimensions previously crashed the filter graph.
- Frontmatter licence corrected to `CC-BY-4.0` to match the documentation licence.

### Verified
- Veo rejects `firstFrameImage` combined with `referenceImages`
  (`Error: Image and reference images cannot be both set.`). The conditioning-mode
  exclusivity in `references/tool-matrix.md` is confirmed against the live API,
  not inferred from documentation.
- Audit script exercised on two independent machines against two unrelated
  datasets, including the ImageMagick-absent fallback path.

## 0.1.0 — 2026-08-10

Initial release.
