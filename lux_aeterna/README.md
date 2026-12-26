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
  and feet are not starred yet; they keep the v3 cold features. **Concept B now has a full-body version** (below).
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
