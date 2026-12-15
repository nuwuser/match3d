# Alekcy – blue tattoo layer (Match3D Reborn)

These are **transparent tattoo layers**, not skins. Each PNG holds only the tattoo. Everything else is fully transparent (alpha 0), so the layer sits on top of whatever skin texture the character uses.

The layers use the UV layouts of `BodyM.obj` and `headm.obj` exactly as supplied.

## Tattoo layers
| Mesh | File | Size | Note |
|------|------|------|------|
| Body | `BodyM_tattoo_layer_843.png` | 843×843 | Matches the skin texture you sent |
| Body | `BodyM_tattoo_layer_1024.png`, `_2048.png`, `_4096.png` | 1024, 2048, 4096 | Same UVs, sharper detail |
| Head | `headm_tattoo_layer_1125x563.png` | 1125×563 | Matches the head texture you sent |
| Head | `headm_tattoo_layer_1024x512.png`, `_2048x1024.png` | 1024×512, 2048×1024 | Same UVs, sharper detail |

- **Which size:** use the size that matches the skin texture in the app, or the largest it accepts. Because UVs are 0–1, any size lines up.
- **Which mesh:** the body layer goes on the body mesh. The head layer goes on the head mesh, and only carries the neck-band tips on the back of the neck.
- **Blending:** these are straight (non-premultiplied) alpha, meant for normal / "over" blending.
- **Edges:** each layer extends a few pixels past the UV island edges, and colour bleeds into the fully transparent pixels. That stops dark fringes or seam lines when the app filters or mipmaps the texture.
- **Skin:** your skin textures are not modified or included.

## Optional maps (`optional/`)
| File | What it is |
|------|------------|
| `*_tattoo_emissive_*.png` | Glow-only map (black background), for an emissive or glow slot if the app has one. A light glow is already in the layer, so keep the emissive strength low. |
| `*_tattoo_mask_*.png` | Tattoo coverage (white = ink). Useful for recolouring or making your own variant. |
| `*_tattoo_height_*.png` | Bump/height for the raised bead edges and the glass bubbles, if the app supports bump maps. |

## Look
- **Ink:** deep-blue ink with a dark navy outline and a bright cyan rim just inside each edge.
- **Interior:** subtle cyan light lines inside the bands.
- **Highlights:** a soft glossy bevel along the band edges.
- **Bubbles:** glass bubbles with dark rims, white highlights and a cyan refraction crescent. They follow the reference sheet: outer thighs, backs of the thighs, shins, upper arms and forearms.
- **Healed-ink realism:** the ink carries the skin's pore detail (from your skin map, same UVs), slightly soft edges with a faint ink bleed, and gently uneven ink density.

## Design decisions
- **Jockstrap: left out completely.** The waistband, pouch and rear straps are transparent.
  - Bands that ran into the jockstrap end in clean tapered points.
  - Small cut-off leftovers were removed.
- **Front "V" bands** (hip to inner thigh) are kept as tattoo. They can be removed on request.
- **Left and right sides mirror each other.** The reference views disagree with each other in places, so I combined them symmetrically.
- **Chest arc:** continues straight across the sternum, and the collar closes in a "V" onto it, as in the reference's front view.
- **Neck bands:** continue a little way up the back of the neck onto the head mesh.
- **Hands and feet:** clear. Bands taper off at the wrists and ankles.
- **Arms: least certain area.** The reference's arm views don't agree with each other, so the arms read as broad coverage with skin windows, rather than the cleanly separated spiral bands of the side view.

## Previews (`preview/`)
- `layer_uv_body.png`, `layer_uv_head.png`: the layers on a checkerboard, showing the transparency.
- `turntable_layer_on_skin.png`, `compare_reference.png`, `closeups_*.png`: the layer composited over your skin with normal blending, rendered on the supplied meshes.
- `843_vs_4096.png`: the 843 px layer compared with the 4096 px layer.
