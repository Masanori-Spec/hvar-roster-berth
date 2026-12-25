# HvarRosterBerth

[配布ZIPをダウンロード](./HvarRosterBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Derive a compact explicit HVAR advance table from an admitted one-axis TrueType variable font's gvar right-phantom variations, with a consumer compatibility gate.**

Two glyphs can have different gvar tuple lists but the exact same advance-update function. For example, a wide triangular region of amplitude 80 equals three local overlapping triangles with amplitudes 40, 80, 40. The table can share one HVAR delta row even when the original tuples and base widths differ.

HvarRosterBerth scans the source, computes exact piecewise-affine delta functions across the full normalized axis, groups equivalent functions, respects optional exact-vector locks, and minimizes the number of rows then active regions and nonzero cells. It constructs a single ItemVariationStore and advance mapping in a separate new font, leaving the original gvar, glyf, hmtx and other raw tables unchanged (head checksum adjustment excepted).

Actual native verification matters. In the included synthetic example all 32,769 normalized F2DOT14 values agree at HarfBuzz design-unit width, yet FreeType/RAQM's scaled pixel advances differ slightly for specific glyphs at fractional instance positions. The default raster gate accepts zero difference; only an explicitly declared pixel tolerance permits export when sampled scaled advances differ. Glyph mask/bbox equality remains mandatory at the tested sizes/locations. No silent cross-renderer equivalence claim.

## Quick start

Python 3.10+, FontTools, Pillow with RAQM/FreeType, installed system HarfBuzz. Optional Inkscape/Fontconfig for visual verification and ReportLab for the overview. Tested Linux with FontTools 4.61.1, HarfBuzz 10.2.0, Pillow FT 2.14.3, Inkscape 1.4. Offline.

    python3 font_export.py scan examples/mixed-source.ttf scanned.json
    python3 hvar_roster.py examples/mixed.json plan.json
    python3 font_export.py apply examples/mixed-source.ttf examples/mixed.json plan.json output-fonts

The included mixed.json explicitly permits a sampled RAQM advance difference up to 1/8 pixel; the scanned default remains 0. The materialized strict-raster.json fixture demonstrates rejection with 0. Review the receipt before deciding whether to permit a nonzero tolerance in your own copy of the spec. No original TTF overwritten. Output directory contains direct.ttf (one row per glyph), vector.ttf (dedup identical vectors), planned.ttf (functional sharing), native.json (raw and consumer evidence). Prepared examples at proof/native.

For a supported existing TTF, scan to a new JSON, edit only max_rows/max_regions, per-glyph lock_vector, raqm_advance_limit. The source hash and extracted identity are verified again before export. To create a synthetic source from an admitted schema, use font_export.py build spec.json fixture.ttf, then scan it again to obtain the source SHA. Build is a fixture creator, not a reconstruction of existing outlines.

### Schema

- schema hvar-roster-1, source_sha256 (hex SHA-256 from native scan, or null for fixture-only build); axis tag (four ASCII chars), min/default/max integers -1000..1000, strictly increasing.
- regions sorted unique list of [start,peak,end] normalized F2DOT14 integers -16384..16384. ≤24 continuous, one-sided triangles with nonzero peak; strictly interior start<peak<end except endpoint peaks ±16384 allowed to coincide with corresponding axis endpoint. No crossing origin, internal degenerate steps or other axes.
- glyphs: 1–32 in original order, .notdef first. name, default advance 1..16384, lsb -8192..8192, one signed integer delta [-4096,4096] per region (sum of right-phantom deltas at same support), lock_vector boolean. Positive width throughout axis.
- max_rows 1..glyph count; max_regions 0..region count. raqm_advance_limit rational string 0..1/2 pixel, default from scan 0. This is a separate sampled native gate, not part of mathematical row optimization.
- Model exact function equivalence equals values at all union breakpoints, even with overlapping supports. Locked vector is retained exactly in HVAR (same full vector over original regions). For an unlocked function class, choose a representative from vectors already provided by glyphs in that class (or zero vector for zero function). If class contains locked rows, retain their distinct vectors and reuse one for unlocked glyphs.

### Optimization

Minimize row count, active region count, nonzero cells, vector rewrites, then lexicographic row/map. All representative choices under the bounded family enumerated (max 262,144). Budget excess: exit 3, no export, report minimum achievable row/region counts. The mathematical optimum is for these candidates and this objective, not global byte size across all possible ItemVariationStore encodings. Even ordinary byte-identical-vector dedup can increase bytes due to index-map cost. Actual HVAR sizes are measured separately.

Apply uses stale/altered plan refusal, native source identity, exact raw table checks, all 32,769 normalized coordinates in native HarfBuzz at UPEM scaling for every glyph and three candidate fonts, FontTools static instance width and outline comparison at knots and interval midpoints, FreeType/RAQM individual glyph masks/bbox/advances at those locations at 48/128 ppem. Source/derivative exact advance comparisons required in HB. A plan may be mathematically feasible yet fail strict RAQM. Any native gate failure exits 2 and does not create output directory. Receipt reports max and first sampled scaled advance change, count and mask/bbox result. Higher tolerance is an explicit author choice, not automatically selected.

### Main results

Mixed 14 direct rows → 11 identical-vector rows → 7 functional rows, 10→4 active regions. HVAR 262/250/120 bytes; other raw font tables preserved. 458,766 glyph-coordinate width records across full normalized grid, each compared with all three derivatives (1,376,298 pair checks), exact. 442 actual FT/RAQM glyph records; 28 sampled advances differ, max 5/64 pixel, no mask/bbox changes. Strict default blocks. Inkscape synthetic multi-glyph PUA text at 17 normalized coordinates: actual axis layout variation observed, before/after all 1,606,500 RGBA pixel records match.

Shared fixture shows global region selection: use three split regions already required by locked independent glyphs instead of activating a new broad region, despite additional nonzero cells. Zero fixture collapses cancelling function to zero row / zero active regions. Locked fixture retains two equivalent but distinct explicitly locked vectors; budget fixture refuses.

### Scope / limits

Local TTF <=8 MiB, strict table allowlist (head,hhea,maxp,OS/2,hmtx,cmap,loca,glyf,name,post,fvar,gvar and optional STAT), one axis, no avar/HVAR/VVAR, no GSUB/GPOS or vertical metrics, no composites/hints, simple glyphs ≤128 real points. Required variable TrueType head flag bit 1 and default lsb=xMin. Only right horizontal phantom deltas; all outline, left phantom and vertical variations zero/omitted. No general shape/sidebearing migration, multiaxis or arbitrary region support, no arbitrary layout table preservation beyond admitted raw tables. No measured speed gain, user demand, other font engine or raster sizes/locations guaranteed. Full normalized grid HB design-unit equality and exact model equivalence are distinct from scaled pixel advance or text raster equivalence. Tolerance sampled at 48/128 ppem, not a universal error bound.

### Sources / distinction

- [OpenType HVAR](https://learn.microsoft.com/en-us/typography/opentype/spec/hvar)
- [OpenType gvar](https://learn.microsoft.com/en-us/typography/opentype/spec/gvar)
- [OpenType variation common formats](https://learn.microsoft.com/en-us/typography/opentype/spec/otvarcommonformats)
- [FontTools varStore](https://fonttools.readthedocs.io/en/latest/_modules/fontTools/varLib/varStore.html)

Different from IupRebaseBerth (real-outline sparse gvar rebasing), AvarWeft (axis map), TailMetricDock (static metric tail), DigitWeft (tabular digits) and MetricSill (vertical metrics). Existing font tools build variation stores; this project audits functional equivalence of alternative one-axis phantom advance tuple decompositions and performs a checked HVAR migration. No novelty claim. See METHODS.md, VERIFICATION.md, README.ja.md. MIT.
