# Alekcy – Attempt 5: groin-hugging V-blades, sharper photoreal ink (Match3D Reborn)

These are **transparent tattoo layers**, not skins. Each PNG holds only the tattoo. Everything else is fully transparent (alpha 0), so the layer sits on top of whatever skin texture the character uses.

The layers use the UV layouts of `BodyM.obj` and `headm.obj` exactly as supplied.

This is a revision of Attempt 4, based on the in-game groin screenshot. Attempt 4 is still in its own folder.

**Use `BodyM_tattoo_layer_2048.png` for the body and `headm_tattoo_layer_2048x1024.png` for the head.** The game rejects images larger than 2048 pixels, so 2048 is the sharpest size it accepts.

## What changed from Attempt 4
- **The V-blades hug the groin and dip into the inner thighs.**
  - Each V-blade no longer stops at the old waistband line. It now runs along the edge of the groin opening (the "wall" where the genital mesh attaches).
  - It stays as close to that edge as it can: about 1.3–1.4 mm of skin at the closest point.
  - It then follows the crease of the groin down and dips into the inner thigh.
  - It ends in a sharp point at about mid-thigh, beside the leg spirals.
- **The jockstrap area is no longer kept blank**, since no jockstrap is worn in game. Only the hands and feet stay clear.
- **Built for the game's 2048 px limit:**
  - The layers were rendered at three times the final size (6144×6144) and shrunk to exactly 2048×2048 with a sharp (Lanczos) filter and a light sharpening pass, so the edges stay crisp.
  - Every fine detail is drawn at least about as wide as one pixel of the 2048 file (about 0.7 mm on the body), so it shows as a crisp line instead of smearing.
- **More photoreal: "healed, new, and almost glows":**
  - **Pigment:** grain and uneven packing in the ink, and faint needle striations running along each band.
  - **Outline:** crisp, with a slight hand-made wobble and natural variation in thickness.
  - **Glow:** less plastic gloss and more inner glow. The cyan rims are brighter, there is a second, finer network of caustic light lines, and a soft halo.
  - **Skin:** your skin map's shading still shows through the ink. Pores and the finest skin furrows (0.1–0.2 mm) are smaller than one pixel of a 2048 texture, so they are left out rather than turned into noise.
- **Everything else is unchanged:** design, palette, neck and collar, pec curls, under-chest tips at the xiphoid, rib gills, arms, back and legs.

| Area | Attempt 5 | Attempt 4 |
|------|-----------|-----------|
| Arms | 52% | 52% |
| Legs | 36% | 35% |
| Torso | 25% | 23% |
| Whole body texture | 29% | 28% |

## Tattoo layers
| Mesh | File | Size | Note |
|------|------|------|------|
| Body | `BodyM_tattoo_layer_2048.png` | 2048×2048, 3.3 MB | **Use this one.** The largest size the game accepts |
| Body | `BodyM_tattoo_layer_1024.png`, `_843.png` | 1024×1024, 843×843 | Smaller and softer |
| Head | `headm_tattoo_layer_2048x1024.png` | 2048×1024 | **Use this one** |
| Head | `headm_tattoo_layer_1125x563.png`, `_1024x512.png` | 1125×563, 1024×512 | Smaller |

- **Which size:** the 2048 files. The 843 file is much softer, because each of its pixels covers about 2.4×2.4 pixels of the 2048 file: see `preview/843_vs_2048.png`. Because UVs are 0–1, any size lines up.
- **Format:** all are standard 32-bit RGBA PNGs, well under 8 MB.
- **Larger sizes removed:** an earlier version of this folder had 6144, 4096 and 3328 px body files and a 3072×1536 head file. The game rejects anything over 2048 px, so they were removed. They are still in the repository history.
- **Which mesh:** the body layer goes on the body mesh. The head layer goes on the head mesh. It only carries the top ends of the neck lines, just under the ears.
- **Blending:** straight (non-premultiplied) alpha, meant for normal / "over" blending.
- **Edges:** each layer extends a few pixels past the UV island edges, and colour bleeds into the fully transparent pixels. That stops dark fringes or seam lines when the app filters or mipmaps the texture.
- **Skin:** your skin textures are not modified or included.

## Optional maps (`optional/`)
| File | What it is |
|------|------------|
| `*_tattoo_emissive_*.png` | Glow-only map (black background), for an emissive or glow slot if the app has one. A glow is already in the layer, so keep the emissive strength low. |
| `*_tattoo_mask_*.png` | Tattoo coverage (white = ink). Useful for recolouring or making your own variant. |
| `*_tattoo_height_*.png` | Bump/height for the raised bead edges and the glass bubbles, if the app supports bump maps. |

The body maps are 2048×2048 and the head maps are 2048×1024.

## The design
- **Under-chest current:** this is the main line.
  - It starts at the xiphoid process, where its tip meets the tip from the other side.
  - It sweeps right under each pec, rises through the armpit and spirals around the arm down to the wrist.
  - A thinner echo blade runs under it, below the pec.
- **Twin sleeve spirals:** a second band forks off at the armpit, half a turn behind the first. Each arm gets two evenly spaced, interleaved spirals with clear skin between them.
- **Pec curls:** a wave crest rises off the under-chest band over the outer pec and curls in toward the sternum.
- **Collar and neck:** a line runs along each collarbone, turns up at the base of the neck and climbs to just under the ear. An echo blade runs beside it.
- **Rib gills:** three tapering gill blades on each side of the ribcage, under the arm.
- **V-blades:** a band runs down each flank and sweeps forward along the hip as one bold blade.
  - It narrows as it reaches the groin and follows the edge of the groin opening.
  - It runs down the groin crease, then widens again as it dips into the inner thigh.
  - It ends in a sharp point at mid-thigh.
- **Back:**
  - Fin blades fan out from the back of each shoulder, over the shoulder blades, toward the spine.
  - A longer blade runs down each side of the back and ends in a wave curl on the lower back.
  - A line of bubbles rises up the spine between the two curls.
- **Legs:** three interleaved spiral blades per leg, with echoes, from the hip down to the lower shin.
- **Bubbles:** glass bubbles in the under-chest band, the arm bands, the shoulder blades, the outer thighs and up the spine.

## Look
Same palette as Attempts 2–4:
- **Ink:** deep-blue ink with a dark navy outline and a bright cyan rim just inside each edge.
- **Interior:** cyan caustic light lines inside the bands, like light through water. There is now a second, finer network of them.
- **Glow:** a soft glow and halo around the bands, stronger than in Attempt 4, with less glossy highlight.
- **Bubbles:** glass bubbles with dark rims, white highlights and a cyan refraction crescent.
- **Healed-ink realism:**
  - Slightly soft edges with a faint ink bleed.
  - Gently uneven ink density, pigment grain and needle striations.
  - Your skin map's light and shade carried through the ink.

## Design decisions
- **Groin edge:**
  - The blades follow the rim of the body mesh's groin opening, 1.3–1.4 mm from it at the closest. That thin strip of skin keeps the dark outline whole, so the edge is not cut off at the seam where the genital mesh attaches.
  - Above and below that stretch the gap opens out naturally with the curve of the body.
- **Inner thighs:** each blade reaches roughly halfway down the inner thigh. It ends about 2–3 cm from the nearest leg spiral, so the two read as separate strokes.
- **Jockstrap area:** no longer kept clear, as asked.
- **Hands and feet:** clear (alpha 0 at every size). The arm bands end at the wrists, and the leg bands end just above the ankles.
- **Left and right sides mirror each other.**

## Previews (`preview/`)
All previews use the 2048 files on the supplied meshes, with the layer over your skin (normal blending).
- `turntable_layer_on_skin.png`: every 45°.
- `closeups_groin_inner_thigh.png`: the groin from the front, 3/4 and below, and the inner thigh with the other leg hidden.
- `attempt4_vs_attempt5.png`, `attempt4_vs_attempt5_groin.png`: Attempt 4 and Attempt 5 side by side, full body and groin, both at 2048.
- `detail_zoom_2048.png`: very close views of the Attempt 4 and Attempt 5 2048 files.
- `843_vs_2048.png`: the 843 px layer compared with the 2048 px layer.
- `closeups_torso.png`, `closeups_arms_legs.png`: closer views of the chest, side, back, neck, arms and legs.
- `layer_uv_body.png`, `layer_uv_head.png`: the layers on a checkerboard, showing the transparency.

The layers have not been tested inside the game yet.
