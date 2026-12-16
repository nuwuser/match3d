# Alekcy – Attempt 4: revised aquatic-tribal tattoo layer (Match3D Reborn)

These are **transparent tattoo layers**, not skins. Each PNG holds only the tattoo. Everything else is fully transparent (alpha 0), so the layer sits on top of whatever skin texture the character uses.

The layers use the UV layouts of `BodyM.obj` and `headm.obj` exactly as supplied.

This is a revision of Attempt 3, based on the in-game feedback. Attempt 3 is still in its own folder.

## What changed from Attempt 3
- **Lower abdomen: one V-blade per side.** On each side, the three lower blades (the lowest rib gill, the V-line echo and the end of the flank band) are now one bold blade. It sweeps forward along the hip and runs down toward the groin, ending in a point to each side of it. It stops just above the waistband, so the jockstrap area stays blank.
- **Arms cleaned up.** The thin echo blades between the large spirals are gone, on both the upper arm and the forearm. Each arm now has just the two large, interleaved spirals.
- **Under the chest: tips meet at the xiphoid.** The under-chest bands are a little sharper and now curve up toward the xiphoid process, the bottom tip of the breastbone. The left and right tips touch there in a point.
- **Everything else is unchanged:** palette, neck and collar, pec curls, the upper rib gills, back and legs.

| Area | Attempt 4 | Attempt 3 |
|------|-----------|-----------|
| Arms | 52% | 64% |
| Legs | 35% | 35% |
| Torso | 23% | 24% |
| Whole body texture | 28% | 30% |

The arms have less ink because the echo blades were removed. The torso is about the same.

## Tattoo layers
| Mesh | File | Size | Note |
|------|------|------|------|
| Body | `BodyM_tattoo_layer_843.png` | 843×843 | Matches the skin texture you sent |
| Body | `BodyM_tattoo_layer_1024.png`, `_2048.png`, `_4096.png` | 1024, 2048, 4096 | Same UVs, sharper detail |
| Head | `headm_tattoo_layer_1125x563.png` | 1125×563 | Matches the head texture you sent |
| Head | `headm_tattoo_layer_1024x512.png`, `_2048x1024.png` | 1024×512, 2048×1024 | Same UVs, sharper detail |

- **Which size:** use the size that matches the skin texture in the app, or the largest it accepts. Because UVs are 0–1, any size lines up.
- **Which mesh:** the body layer goes on the body mesh. The head layer goes on the head mesh. It only carries the top ends of the neck lines, just under the ears, and is the same as in Attempt 3.
- **Blending:** these are straight (non-premultiplied) alpha, meant for normal / "over" blending.
- **Edges:** each layer extends a few pixels past the UV island edges, and colour bleeds into the fully transparent pixels. That stops dark fringes or seam lines when the app filters or mipmaps the texture.
- **Skin:** your skin textures are not modified or included.

## Optional maps (`optional/`)
| File | What it is |
|------|------------|
| `*_tattoo_emissive_*.png` | Glow-only map (black background), for an emissive or glow slot if the app has one. A light glow is already in the layer, so keep the emissive strength low. |
| `*_tattoo_mask_*.png` | Tattoo coverage (white = ink). Useful for recolouring or making your own variant. |
| `*_tattoo_height_*.png` | Bump/height for the raised bead edges and the glass bubbles, if the app supports bump maps. |

## The design
- **Under-chest current:** this is the main line. It starts at the xiphoid process, where its tip meets the tip from the other side. It sweeps right under each pec, rises through the armpit and spirals around the arm down to the wrist. A thinner echo blade runs under it, below the pec.
- **Twin sleeve spirals:** a second band forks off at the armpit, half a turn behind the first. Each arm gets two evenly spaced, interleaved spirals with clear skin between them.
- **Pec curls:** a wave crest rises off the under-chest band over the outer pec and curls in toward the sternum.
- **Collar and neck:** a line runs along each collarbone, turns up at the base of the neck and climbs to just under the ear. An echo blade runs beside it.
- **Rib gills:** three tapering gill blades on each side of the ribcage, under the arm.
- **V-blades:** a band runs down each flank, sweeps forward along the hip and runs down toward the groin as one bold blade. It ends in a point just above the waistband.
- **Back:**
  - Fin blades fan out from the back of each shoulder, over the shoulder blades, toward the spine.
  - A longer blade runs down each side of the back and ends in a wave curl on the lower back.
  - A line of bubbles rises up the spine between the two curls.
- **Legs:** three interleaved spiral blades per leg, with echoes, from the hip down to the lower shin.
- **Bubbles:** glass bubbles in the under-chest band, the arm bands, the shoulder blades, the outer thighs and up the spine.

## Look
Same palette as Attempts 2 and 3:
- **Ink:** deep-blue ink with a dark navy outline and a bright cyan rim just inside each edge.
- **Interior:** cyan caustic light lines inside the bands, like light through water.
- **Highlights:** a soft glossy bevel along the band edges, and a faint glow around them.
- **Bubbles:** glass bubbles with dark rims, white highlights and a cyan refraction crescent.
- **Healed-ink realism:** the ink carries the skin's pore detail (from your skin map, same UVs), slightly soft edges with a faint ink bleed, and gently uneven ink density.

## Design decisions
- **Jockstrap: left out completely.** The waistband, pouch and straps are fully transparent, and no band comes within a few millimetres of them. The V-blades point down toward the groin but stop above the waistband.
- **Xiphoid join:** each under-chest tip runs about a millimetre past the centre line, so the two tips always read as touching rather than leaving a hairline gap.
- **Hands and feet:** clear. The arm bands end at the wrists, and the leg bands end just above the ankles.
- **Left and right sides mirror each other.**

## Previews (`preview/`)
- `turntable_layer_on_skin.png`: the layer over your skin (normal blending) on the supplied meshes, every 45°.
- `closeups_torso.png`, `closeups_arms_legs.png`: closer views of the chest, side, back, neck, arms and legs.
- `attempt3_vs_attempt4.png`: Attempt 3 and Attempt 4 side by side, front and back.
- `layer_uv_body.png`, `layer_uv_head.png`: the layers on a checkerboard, showing the transparency.
- `843_vs_4096.png`: the 843 px layer compared with the 4096 px layer.
