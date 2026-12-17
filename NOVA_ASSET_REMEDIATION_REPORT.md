# NOVA gift & sticker asset remediation report

## Summary

| | Before | After |
|---|---|---|
| Gifts | 60 files, all rectangular crops of the sprite sheet; the large majority showed neighbouring artwork in the frame, subjects cut off at crop edges and hard black-matte halos | 60 individual subjects re-extracted from the original sheet |
| Stickers | 35 files cropped on a fixed grid: props cut in half (hearts, signs), slivers of the neighbouring sticker, a stray "Z" on the wrong sticker | 35 individual stickers re-extracted from the original sheet |
| Canvas | 256x256 RGBA, but inconsistent subject size/padding | 256x256 RGBA, subject fitted (contain, centred, no distortion) with 10px padding |
| IDs / filenames / catalogue mapping | unchanged | **unchanged** (`gift_01..60.png`, `sticker_01..35.png`; catalogues, prices, rarity, motion specs untouched) |

Total assets inspected: **95** (60 gifts + 35 stickers). Assets replaced: **95**. Brand, logo, level-frame, icon and splash assets: **not touched** (SHA-256 manifest `docs/ASSET_INTEGRITY.json`; the pre-repair hashes are kept in `docs/ASSET_INTEGRITY_PRE_REPAIR.json`, and only the 95 gift/sticker entries differ).

## Defects discovered (old assets)

* **Visual inspection** (contact sheets of the old files on mid-gray, light and dark backgrounds, `before_*` renders): the large majority of the 60 gifts contained slivers/fragments of neighbouring gifts and an opaque near-black halo around the subject; many were cropped (e.g. Gold Supercar, Private Jet, Luxury Yacht, Royal Castle, Smartwatch, Crimson Superbike). most of the 35 stickers had neighbour slivers on their edges (25 detected by an edge-fragment measurement, more by eye); several had parts cut off (heart in Heart Kiss, sign in Blank Note, laptop in Laptop Work, "Zz" in Sleepy Zzz).
* **Numeric measurement** (same criteria used by `apps/mobile/src/__tests__/asset-quality.test.mjs`): 50 of 95 old files contain a detached fragment >= 300px away from the main artwork; 3 are undersized in their canvas. The numeric checks catch only a subset of what is visible (they cannot see a sliver that touches the subject), which is why they are a gate and not proof.
* Root causes: (a) fixed-grid rectangular crops from sheets whose artwork does not sit on a uniform grid (the gift sheet's column pitch is ~165px, not width/10); (b) a luminance threshold on the black matte that left an opaque dark rim.

## Repairs

Reproducible scripts (committed; they regenerate all 95 shipped files **byte-for-byte**, checked by `scripts/verify-offline.sh`):

* `scripts/assets/extract_stickers.py` - the sticker sheet has a real alpha channel. The 35 largest connected components are the mascot bodies; detached decorations (sparkles, tears, hearts, confetti, "Z z") are grouped by proximity and given to the nearest body; soft glow fringes are kept only when they belong to the same sticker; everything else is transparent. No rectangular crop.
* `scripts/assets/extract_gifts.py` - the gift sheet is opaque RGB on black. The 60 large object cores are ordered by reading order (asserted: exactly 10 per row, 6 rows), everything else floods from the nearest core by watershed (cuts run through the dark gaps between artworks); alpha is rebuilt from the black matte (interior of the subject opaque, genuinely dark parts such as panda fur/watch strap kept opaque, thin aura rings made transparent, colour un-premultiplied so the black fringe disappears).
* `scripts/assets/common.py` - crop to the alpha bounding box and fit to the 256 canvas without distortion.
* Originals are stored in `docs/asset-sources/` (`nova_gift_sheet_original.png`, `nova_sticker_sheet_original.png`).

## Application rendering (Phase 4)

Every consumer renders the assets in square containers with `contentFit="contain"` (GiftDrawer grid and animated preview, GiftAnimationOverlay stage and banner, GiftMotionStage, chat sticker picker and bubbles, live/party room comments and quick reactions, AnimatedSticker, FloatingReactions, new GiftHistoryCard). Because the repaired files share one canvas and padding, sizes are now consistent; no component change was required for the images themselves. Reduced-motion, animation cleanup and Android-friendly lite modes were already in place from the previous release. **These components were not executed in this environment** (see RELEASE_STATUS.md).

## Visual inspection procedure and honest status

1. I rendered every repaired asset on neutral gray, light (#ECEEF4 / #F0F0F6) and dark navy backgrounds and looked at the contact sheets (`NOVA_GIFTS_CONTACT_SHEET.png`, `NOVA_STICKERS_CONTACT_SHEET.png`).
2. I zoom-inspected 256px renders of 21 gifts (those most at risk: dark parts, thin parts, overlapping glows) and 6 stickers on light and navy backgrounds. The audit CSV marks exactly which were zoom-inspected.
3. I confirmed in the running browser preview (`preview/index.html`, `docs/preview-screenshots/`) that the repaired Private Jet and others render whole with their motion.
4. Automated gate: `asset-quality.test.mjs` (96 tests: PNG validity, 256x256 RGBA, no visible pixels in the outer 4px border, transparent corners, plausible opaque fraction, no large detached fragments, catalogue references). It fails 41 of its 96 checks against the old assets and passes all 96 on the new ones.

Statuses: **VERIFIED** = seen on contact sheets (light + dark) and passes the automated gate; **PARTIALLY VERIFIED** = verified with a disclosed residual.

## Residual issues (not hidden)

1. **Dark-blue aura outline on light backgrounds (all gifts, minor).** The source artwork carries its own dark-blue glow. It is correct on the app's dark glass surfaces and appears as a thin outline on very light backgrounds. A tuned stricter variant did not remove it without cutting real artwork, so I kept the validated parameters. A clean fix needs the artwork re-exported with a transparent background (or manual retouching).
2. **gift_29 Smartwatch (PARTIALLY VERIFIED):** a few see-through speckles on the dark strap, visible only against very light backgrounds.
3. **Resolution:** the source sheets are low resolution (each gift ~140-160px, each sticker ~190-220px). The 256px assets are scaled with Lanczos; no detail was invented. Higher-resolution originals would give crisper results.
4. **sticker_06 and sticker_15** have intentionally detached decorations (sparkle trio; "Z z"); the strict numeric "fragment" metric flags them, the tests and CSV record them as intentional after visual confirmation.
5. Aesthetic judgement is mine (I inspected images; no second reviewer). The CSV lists which assets were zoom-inspected so a reviewer can target the rest.

## Regression tests

`apps/mobile/src/__tests__/asset-quality.test.mjs`: 96 / 96 pass on the repaired assets (41 failures on the old ones). The whole suite results are in `RELEASE_STATUS.md`.
