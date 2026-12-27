# LUX AETERNA — The Living Universe

*Dipped in the Stars* · first head workups (three concepts), each with an early continuation onto the neck and body.

Built from the completed cold face (`MALE_head08_cold_soft_ears.png`, blushes kept) and the latest finished vine layer
(`MALE_vines_realistic_v3_with_bites_blush_nails_layer.png`). Its vine routes guide the star streams on the body. Its
blushes, 12 extra bites and black nails are carried over exactly.

![overview](lux_aeterna_overview.jpg)

| Concept | Idea |
|---|---|
| **A · Cosmic Current** | One asymmetric river of starlight. It enters high on the left forehead, crosses to the right temple past a spiral galaxy with lensing arcs, and curves in an S over the right cheekbone. From there it runs down the jaw and neck to a barred-spiral nucleus under the right collarbone, then follows the vine routes down the chest and spine. |
| **B · Deep Field Incarnate** | The face as a window onto a Hubble-style deep field. 143 individually built galaxies across the face, neck and upper body, of every type (spiral, barred, elliptical, edge-on, irregular, distant smudges). Also: an interacting pair joined by a tidal stream, globular clusters, a lensing cluster with Einstein arcs on the forehead, and foreground stars with 8-point spikes. A translucent pearl-silver veil keeps the eyes, nose and lips clear. A galaxy sits at the base of the throat, and the field continues over the collarbones and shoulders. |
| **C · Lux Aeterna Couture** | Porcelain skin left almost bare and lit like jewellery. A radiant 8-point star sits at the outer corner of the right eye, with an Einstein arc around the eye and radiance sweeping back over the temple. A stream of stars, brightest first, runs under the right cheekbone, with a constellation on the left cheekbone. Also: an opal sheen on the high planes, a star cuff up the right ear, a cascade down the neck to a star brooch at the collarbone with a fine orbit along it, and a whisper of pearl on the lips. |

## Which file goes where

In each concept folder (`A_cosmic_current/`, `B_deep_field_incarnate/`, `C_lux_aeterna_couture/`):

| File | Use |
|---|---|
| `MALE_head08_cold_soft_ears_LUX_?.png` | **Head overlay slot.** The full head texture (cold head + art), 2048×1024. Replaces `MALE_head08_cold_soft_ears.png`. |
| `MALE_LUX_?_body_layer_with_bites_blush_nails.png` | **Body overlay slot over skin 08.** 2048×2048 RGBA: the star art plus the v3 cold features (blushes, bites, black nails). |
| `LUX_?_head_overlay_RGBA.png` | The head art alone, transparent. "Over" the cold head it reproduces the head texture (to within 8-bit rounding). |
| `layers/head_layer_01…10_*.png` | The ten separate head layers, for non-destructive editing. Stack them 01→10 with normal alpha "over". |
| `previews/` | HD face (bright and dark lighting), a close-up, the neck and body continuation, the UV-space workup with the UV wire, and a distance check. |

The head layer stack: `01_pearl_complexion`, `02_atmosphere_veil` (the localized silver-grey shadows that let white
read on pale skin), `03_nebula_filaments`, `04_galaxies`, `05_stardust`, `06_stars`, `07_spikes_halos`,
`08_spectral_accents`, `09_optics_linework`, `10_blush_and_lip_pearl`.

`eyes/` holds flat concept swatches for the heterochromia: one porcelain-white opal eye, one obsidian eye with stars.

## How it was made

* Every star, galaxy, filament and stream is painted per texel from the texel's **3D position on the game mesh**. It
  is not painted on the flat UV image. Shapes stay round despite UV distortion, and the art runs unbroken across UV
  seams and across the head↔body join. Near that join both textures are softened to the body's texel size so the
  detail matches on each side.
* Dimensions, UVs and topology are unchanged. The eye-socket and mouth-interior islands are left untouched.
* Masks hold the art back from the blush (nose, cheeks, lips, ears), the lips and the eyelid margins, so the cold-face
  blush stays visible beneath the formations.
* The palette stays mostly white, pearl, ivory, moonstone, silver and platinum, with rare touches of icy cyan, pale UV,
  champagne and rose. Nothing glows or blooms. Brightness comes from white-hot cores against soft local shadow.

## Checks (all passed)

* Head textures 2048×1024; body layers 2048×2048 RGBA; nothing over 2048 px.
* The head overlay "over" the cold head matches the delivered head texture to within 1 level of 8-bit rounding. The
  head texture is identical to the cold head wherever there is no art.
* No hidden colour under zero alpha in any overlay.
* Over skin 08, each body layer reproduces the v3 cold features wherever there is no art (p99 difference
  0.4 levels across about 1.1–1.2 million texels). The nails match v3 to within rounding.

## Limitations: please read

* **No eyeballs were supplied.** The head mesh has empty eye openings, so the previews use illustrative eyeballs and the
  swatches are concept art. They are not game-ready eye textures; that needs the game's eye mesh/UV.
* **No hair asset was supplied.** The platinum hair is not shown.
* **Not yet tested in-game.** The previews come from an offline renderer using the supplied meshes, with approximate
  lighting. For cleaner previews it averages the head/body normals at the neck join; the textures are unaffected.
* For concepts A and C the body continuation is **preliminary**: neck, collarbones, chest and back. Arms, hands, legs
  and feet are not starred yet; they keep the v3 cold features. **Concept B now has a full-body version** (below),
  and a **v2 with a bold face** to match the body (further below).
* Nails stay the v3 black (pearl nails are an option). The VOID chest scars are not included (also an option).

## Concept B · full body: the celestial being

`B_deep_field_incarnate/full_body/` takes Deep Field Incarnate over the whole body: arms, hands, torso, legs and feet.

![full body](B_deep_field_incarnate/full_body/previews/B_fullbody_bright.jpg)

| File | Use |
|---|---|
| `MALE_LUX_B_FULLBODY_celestial_layer_with_bites_blush_nails.png` | **Body overlay slot over skin 08.** 2048×2048 RGBA, 7.4 MB: the full-body star painting plus the v3 cold features (blushes, bites, black nails). |
| `MALE_head08_cold_soft_ears_LUX_B.png` | **Head overlay slot.** The concept B head, unchanged; copied here so the folder is complete. |
| `previews/` | Full body in bright and dark light; torso, arms and legs; 12 close-ups; the UV workup. |

What is painted:

* **Two great galactic rivers in a double helix.**
  * The front river starts on the back of the left hand, spirals up the left arm and sweeps across the chest to the
    right hip. It then spirals down the right leg to the foot.
  * The back river mirrors it: right hand, up the right arm, across the back, then down the left leg to the heel.
  * Both are painted as star clouds: milky opalescent blue-white where thin, white and then peach-white in the dense
    cores. They have lavender dust lanes, fine white filaments and iridescent thin-film rims (ice, periwinkle,
    lavender, rose).
* **Counter-strands** braid every limb the other way round. A fine star stream runs down the spine.
* **Formations:**
  * A grand spiral galaxy on the upper back and an inclined spiral on the abdomen.
  * An interacting galaxy pair with a tidal bridge on the left thigh.
  * A supernova-remnant shell on the lower back.
  * Nebulae on the shoulders, forearms and a calf.
  * Spirals on the flank, the arms, the calf and shin, the wrist, the backs of both hands and both feet.
  * Six globular clusters and about 100 small deep-field galaxies.
* **Stars:** 57 bright stars with diffraction spikes, about 140,000 fine stars, and an opal play-of-colour with a pearl
  sheen over the whole painting.
* **What stays:**
  * The blushes (art is held back on them), all the bites and the black nails.
  * Around the neck join the layer is identical to the original concept B layer, so it meets the concept B head
    exactly as before.

Checks (all passed):

* 2048×2048 RGBA, 7.4 MB, no hidden colour under zero alpha.
* Where there is no art, the layer is exactly the v3 cold features (alpha difference 0). The nails over skin 08 match
  v3 exactly.
* Around the neck join (texels within 3.5 cm of the seam), the worn result is identical to the shipped concept B layer.
* The rivers and galaxies flow across UV seams and between neighbouring limbs without cut lines. Each river is built
  from overlapping, softly weighted pieces, so where its arm and torso stretches meet they blend instead of switching.
* About 70% of the body carries art at more than 20% opacity. Skin shows through everywhere.

Limitations: the look relies on white-hot cores against silver-grey shadow, with no emission or bloom. In dim light it
reads as silver marbling with fine stars (see `B_fullbody_dark.jpg`). Not yet tested in-game. The base skin's own grey
crotch patch is left untouched.

## Concept B · full body v2: the bold face

`B_deep_field_incarnate/full_body_v2_bold_face/` gives the face as much of the painting as the body. In v1 the face
kept concept B's fine deep field, which almost vanished in dim light. Now the body's galactic rivers climb the neck
and sweep across both cheeks, the temples and the forehead.

![bold face](B_deep_field_incarnate/full_body_v2_bold_face/previews/B2_face_bright_dark.jpg)

**The head now comes as a layer**, like the body: wear the plain head 08 and put the head layer in the head overlay
slot. The layer carries the cold face (nose, cheek and chin blush, ear flush, under-eye shade) and the star art, and is
transparent elsewhere, so the head skin underneath shows through and adjusts with it.

**Use the head layer and the body layer together.** The rivers cross the neck join, so the head only lines up with
this body layer.

| File | Use |
|---|---|
| `MALE_LUX_B_BOLD_head_layer_with_cold_face_blush.png` | **Head overlay slot, over the plain head 08.** 2048×1024 RGBA, 2.7 MB: the cold face (blush kept) + the face definition + the star art. **Recommended.** |
| `MALE_LUX_B_FULLBODY_BOLD_celestial_layer_with_bites_blush_nails.png` | **Body overlay slot over skin 08.** 2048×2048 RGBA, 7.4 MB: the v1 full-body painting with the rivers carried up the neck, plus the v3 cold features (blushes, bites, black nails). |
| `MALE_head08_cold_soft_ears_LUX_B_BOLD.png` | The same face as a full head texture (2048×1024 RGB), for the old full-texture route only. Updated to match the layer. |
| `previews/` | The face in bright and dark light; the face sharpened (before and after); before and after in dark light; close-ups of the face, the jaw join and the neck; the full body in bright and dark light; the head layer itself over a checkerboard. |

What is painted on the face:

* **The main river** rises from the left collarbone and up the left side of the neck. It crosses the left cheek beside
  the eye, climbs the left temple and arcs over the forehead towards the right brow.
* **A counter-strand** comes up from the right shoulder, the right side of the neck and the right cheek to the right
  temple.
* **A spiral galaxy** over the right brow, where the forehead arc curls in.
* Both rivers are painted as on the body: milky blue-white star clouds with white cores, broad soft lavender dust
  lanes, fine filaments and iridescent rims. On the face the clouds are rounder and the lanes broader than on the body,
  so they read at a distance.
* About 13,000 fine and mid stars spread over the face and neck together, so they carry on across the join. There are
  three bright four-point stars (left cheek, forehead, right cheek) and the same opal play-of-colour and pearl sheen
  as the body.
* Concept B's own face galaxies and stars stay and sit on top of the rivers.
* **Kept clear:** the eyes and eyelids, the lips, the nose blush and the ears. Art is held back on the blushes, and
  star clumps are kept off the nose, lids and lips. The scalp above the hairline is mostly left bare for the platinum
  hair.

The face sharpened (in the head layer; see `B2_face_sharpened_before_after.jpg`):

* Crisper features: the lids, nostrils, lips and ear folds get gentle extra local contrast. This fades out before the
  neck join, so the join is unchanged.
* A soft, cool lash line along the upper lids (strongest towards the outer corners), a faint lower line, a soft lid
  crease and a small pearl highlight at the inner corners. No eyeliner wings.
* Lips: a cooler, more even rose, a little deeper towards the inner edge and corners, with a soft highlight on the
  lower lip. Matte, not metallic.
* The orange inside of the open mouth is now a cool dusky rose that matches the cold lips.
* The star clouds on the face (veils, filaments, iridescent rims) are a little crisper. The stars were already sharp.
* Fixed: a white dotted line down the middle of the open mouth (UV gutter bleed in the old full texture). Also
  removed: two faint grey streaks on the back of the head that came from the cold head texture.

Checks (all passed):

* Head layer: 2048×1024 RGBA, 2.7 MB, no hidden colour under zero alpha. The checkerboard preview shows where it is
  transparent; the scalp is almost entirely clear.
* **Blush kept:** over the plain head 08, the nose, cheek and ear colours match the previous bold face (mean Lab
  differences under 0.4).
* Over the plain head 08, the layer matches the updated full texture to within ΔE 0.7 on average (95th percentile 1.6).
  The plain head 08 used for this was your 35.jpg.
* Body layer: 2048×2048 RGBA, 7.4 MB, no hidden colour under zero alpha. Only the neck, shoulders and upper chest
  changed from v1 (1.38 to 1.58 m above the floor). The rest of the layer, nails included, is identical to the v1
  full-body layer.
* Neck join: the worn colour difference across the seam averages 2.9 levels (95th percentile 10). That is within the
  painting's own texel-to-texel variation on the body side (2.9, 95th percentile 11). Extreme close-ups of the seam
  show no line.

Limitations: no emission or bloom, so in dim light the face reads as silver marbling, as the body does (see
`B2_before_after_dark.jpg`). Not yet tested in-game. The head layer is built against the plain head 08 (your 35.jpg);
over a different head skin the cold face and lips will shift with it. The v1 files stay in `full_body/` if you prefer
the subtler face.
