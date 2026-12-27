# NOX AETERNA — The Demon of the Deep Void

*Cut from the night* · the dark twin of Lux Aeterna (concept B, bold face). The angel was painted in starlight. The demon
is cut out of the night: rivers of starry void across pale skin, black holes burning in the dark, and a masquerade of night
across the eyes.

![the angel and the demon](previews/NOX_vs_LUX_angel_and_demon.jpg)

## Which file goes where

| File | Slot | What it is |
|---|---|---|
| `MALE_NOX_AETERNA_body_layer_with_bites_blush_nails.png` | **Body overlay slot**, over skin 08 (`34.jpg`) | 2048×2048 RGBA: the void art plus the v3 cold features (blushes, bites, black nails). |
| `MALE_NOX_AETERNA_head_layer_with_cold_face_blush.png` | **Head overlay slot**, over plain head 08 (`35.jpg`) | 2048×1024 RGBA: the void art over the sharpened cold face, blush kept. |

Both are layers: they go **on top of** the skin, and everywhere outside the art the skin shows through untouched.

## The design

* **The sash.** One river of void runs from the right hand up the whole right arm and over the shoulder. It crosses the
  chest past the heart black hole and the belly to the left hip, then runs down the left leg into a stocking. On the
  back, a second river crosses from the right shoulder through the large edge-on black hole to the left hip. Lux's
  rivers of light ran the same routes.
* **The limbs.** A full right sleeve fades onto the back of the hand; the nails stay bare and black. There is also a short
  left glove, a left stocking up to mid-thigh and a right anklet. Each edge follows the limb's own shape.
* **The face.** A masquerade of starry void covers both eyes. Its upper edge sits a finger above the brows and dips at the
  bridge; its lower edge runs along the tops of the cheekbones. On the left it sweeps up the temple into a wing that holds
  a small black hole. The forehead, nose, cheeks (and their blush), lips and ears stay clear. From the chest river, a
  plume of void rises up the right side of the neck to the jaw hinge.
* **Black holes.** The back (edge-on, the largest), the heart, the right forearm (with relativistic jets), the left shin
  (face-on), the left temple, and two tiny ones on the hands. Each is ray-traced in Schwarzschild geometry: the lensed
  star field behind it, a Doppler-brightened accretion disc, and the thin photon ring.
* **Inside the void.** Deep violet-black space with faint crimson and violet nebulosity, dust lanes, star clouds, about
  forty tiny distant galaxies, a few bright spiked stars, and a faint black-opal play of colour. Nothing glows or blooms:
  it is paint, so in dim light it stays deep.
* **The edges.** The void breaks into soft, curling tongues of smoke, like ink poured into water. Where it thins over the
  skin it passes through cool grey, never a maroon wash over pink.
* **Kept:** every blush (face, nose, ears, knees), all the bites, and the black nails. The bites and blushes lie on the
  skin's surface, so they stay visible over the void.

## Previews

* `previews/NOX_fullbody_bright.jpg`, `previews/NOX_fullbody_dark.jpg`: the full body from four sides, in bright and dark light.
* `previews/NOX_face_bright_dark.jpg`: the face from four sides, in both lights.
* `previews/NOX_closeups.jpg`: the mask, the temple wing, the neck, the black holes and the hand fade.
* `previews/NOX_vs_LUX_angel_and_demon.jpg`: Lux and Nox side by side.
* `previews/NOX_layers_uv.jpg`: the two layers themselves, over a checkerboard (checkerboard = transparent).

## How it was made

As with Lux, everything is painted per texel from the texel's **3D position on the game mesh**, never on the flat UV
image. Shapes therefore stay true despite UV distortion, and the void runs unbroken across UV seams and across the
head↔body join at the neck. Dimensions, UVs and topology are unchanged.

## Checks (all passed)

* Body layer 2048×2048 RGBA (3.7 MB); head layer 2048×1024 RGBA (1.8 MB). Nothing over 2048 px, and both are well under
  8 MB.
* Neither layer hides any colour under zero alpha.
* Each layer over its base (skin 08 or plain head 08) reproduces the designed look to within 1 level of 8-bit rounding.
* **The face's blush is untouched.** The nose, cheek and ear blush and the lips match the sharpened cold face exactly
  (ΔE about 0.1, which is rounding).
* **The body's cold features are untouched.** Wherever there is no void (about 60% of the body), the layer over skin 08 is
  exactly the v3 cold-feature skin. The black nails match to within 1 level.
* **The neck join.** Head and body meet with a mean colour difference of 3 levels (p95 under 7), smoother than the Lux bold face.
* Deep void is fully opaque in the layer, so the pink skin underneath can't tint it maroon in-game. Its soft edges thin
  through cool grey instead.

All numbers are in `checks.json`.

## Limitations: please read

* **No eyeballs were supplied.** The previews use illustrative obsidian eyes; they are not part of the files.
* **No hair asset was supplied**, so the previews show the scalp bare. The mask and its temple wing sit below the hairline.
