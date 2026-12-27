# NOX AETERNA — The Demon of the Deep Void

*Cut from the night* · the dark twin of Lux Aeterna (concept B, bold face). The angel was painted in starlight. The demon
wears the night itself: rivers of deep space in soft clouds across pale skin, full of jewel-toned nebulae, star clouds and
galaxies, with black holes burning in the dark and a masquerade of night across the eyes.

**This is v2.** v1 cut the void out with curling smoke edges. Up close that was striking, but from a distance it read as
black splotches, and its stars and galaxies only showed when zoomed in. v2 keeps the same composition and repaints it in
Lux's cloud language (compare them in `previews/NOX_v1_vs_v2.jpg`). The file names are unchanged, so the same links now
serve v2.

![the angel and the demon](previews/NOX_vs_LUX_angel_and_demon.jpg)

## Which file goes where

| File | Slot | What it is |
|---|---|---|
| `MALE_NOX_AETERNA_body_layer_with_bites_blush_nails.png` | **Body overlay slot**, over skin 08 (`34.jpg`) | 2048×2048 RGBA: the night art plus the v3 cold features (blushes, bites, black nails). |
| `MALE_NOX_AETERNA_head_layer_with_cold_face_blush.png` | **Head overlay slot**, over plain head 08 (`35.jpg`) | 2048×1024 RGBA: the night art over the sharpened cold face, blush kept. |

Both are layers: they go **on top of** the skin, and everywhere outside the art the skin shows through untouched.

## What changed in v2

* **Soft cloudy borders instead of smoke splotches.** Every edge (the rivers, the sleeve, stocking, glove and anklet, the
  mask, the neck, the black holes' surrounds) is now a smooth, gently billowing gradient. A marbled cloud haze carries it
  out into the skin, the way Lux's clouds faded.
* **The colour of the fade.** It runs from skin, through a luminous lilac, periwinkle or orchid haze, then saturated
  violet, sapphire and magenta, then deep plum and navy, to the night itself. It never passes through dark pink, so the
  game can't turn it maroon.
* **Vibrant inside.** Jewel emission nebulae (rose-magenta, crimson, violet, sapphire, a touch of teal) with fine
  filaments, silver Milky Way star clouds along the rivers, black dust rifts, and a few pockets of true night that the
  stars fill.
* **Far more stars.** About 50,000 fine stars and 2,350 brighter ones (v1 had 26,000 and 940), gathered thickest in the Milky Way clouds, plus 40 spiked bright stars and 7 globular star clusters.
* **Galaxies that read from across the room.** Eight big galaxies, 5 to 11 cm across, sit in the deepest night. There is a large tilted spiral along the sash on the belly, a spiral on the lower back, and spirals on the right upper arm (front and back, one of them barred), the right forearm, the back of the right shoulder and the left calf. An elliptical sits on the left hip. Around them are 14 medium and 44 small galaxies; v1 had only about forty tiny ones.

## The design

* **The sash.** One river of night runs from the right hand up the whole right arm and over the shoulder. It crosses the
  chest past the heart black hole and the belly (where a large spiral galaxy lies along it) to the left hip, then runs
  down the left leg into a stocking. On the back, a second river crosses from the right shoulder through the large
  edge-on black hole to the left hip. Lux's rivers of light ran the same routes.
* **The limbs.** A full right sleeve fades onto the back of the hand; the nails stay bare and black. There is also a short
  left glove, a left stocking and a right anklet. Each edge follows the limb's own shape, and the hand and foot fades end
  before the fingers and toes.
* **The face.** A masquerade of starry nebula covers both eyes, with soft cloudy edges. Its upper edge sits a finger above
  the brows and dips at the bridge; its lower edge runs calmly along the tops of the cheekbones. On the left it sweeps up
  the temple into a wing that holds a small black hole. The forehead, nose, cheeks (and their blush), lips and ears stay
  clear. From the chest river, a stream of night rises up the right side of the neck to the jaw hinge, unbroken across
  the head↔body join.
* **Black holes.** The back (edge-on, the largest), the heart, the right forearm (with relativistic jets), the left shin
  (face-on), the left temple, and two tiny ones on the hands. Each is ray-traced in Schwarzschild geometry: the lensed
  star field behind it, a Doppler-brightened accretion disc, and the thin photon ring.
* **Kept:** every blush (face, nose, ears, knees), all the bites, and the black nails. The bites and blushes lie on the
  skin's surface, so they stay visible over the night.

## Previews

* `previews/NOX_v1_vs_v2.jpg`: v1 and v2 side by side (front, back, face, the sash).
* `previews/NOX_fullbody_bright.jpg`, `previews/NOX_fullbody_dark.jpg`: the full body from four sides, in bright and dark light.
* `previews/NOX_face_bright_dark.jpg`: the face from four sides, in both lights.
* `previews/NOX_closeups.jpg`: the mask, the temple wing, the neck, the black holes, a spiral galaxy and the hand fade.
* `previews/NOX_vs_LUX_angel_and_demon.jpg`: Lux and Nox side by side.
* `previews/NOX_layers_uv.jpg`: the two layers themselves, over a checkerboard (checkerboard = transparent).

## How it was made

As with Lux, everything is painted per texel from the texel's **3D position on the game mesh**, never on the flat UV
image. Shapes therefore stay true despite UV distortion, and the art runs unbroken across UV seams and across the
head↔body join at the neck. Every noise field uses fixed constants, and near the join both textures soften their edges
to the same texel size, so the two sides match. Dimensions, UVs and topology are unchanged.

## Checks (all passed)

* Body layer 2048×2048 RGBA (5.1 MB); head layer 2048×1024 RGBA (2.0 MB). Nothing over 2048 px, and both are well under
  8 MB.
* Neither layer hides any colour under zero alpha.
* Each layer over its base (skin 08 or plain head 08) reproduces the designed look to within 1 level of 8-bit rounding.
* **The face's blush is untouched.** The nose, cheek and ear blush and the lips match the sharpened cold face with no art
  on it (ΔE at most 0.11, which is rounding).
* **The body's cold features are untouched.** Wherever there is no art (about half the body), the layer over skin 08 is
  exactly the v3 cold-feature skin. The black nails match to within 1 level.
* **The neck join.** Head and body meet with a mean colour difference of 2.6 levels (p95 6.7). That is smoother than v1
  (3.2) and than the Lux bold face (2.9, p95 10.4).
* **No maroon.** Over 80% of the deep night is fully opaque in the layers, so the pink skin underneath can't tint it
  in-game. The soft edges fade through lilac, periwinkle and orchid, never dark pink.

All numbers are in `checks.json`.

## Limitations: please read

* **No eyeballs were supplied.** The previews use illustrative obsidian eyes; they are not part of the files.
* **No hair asset was supplied**, so the previews show the scalp bare. The mask and its temple wing sit below the hairline.
* **v1 is still in the git history** (commit 9240649) if you ever want it back.
