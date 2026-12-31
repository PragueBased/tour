# Monstera leaf textures

Five leaves (`01`-`05`), 2048 x 2048 PNG, made from reference photos. `05` is an ageing leaf with yellow edges and dry tips.

| File | Use | Colour space |
|---|---|---|
| `*_basecolor.png` | Colour, with the cutout in the alpha channel | sRGB |
| `*_opacity.png` | The same cutout as a separate mask | Non-Color |
| `*_normal.png` | Vein relief, OpenGL (+Y), as used by Blender and glTF | Non-Color |
| `*_roughness.png` | Surface gloss | Non-Color |

- For DirectX-style engines (e.g. Unreal), flip the green channel of the normal map.
- Colour extends past the leaf edge, so there is no halo when textures are filtered.
- Normal and roughness are estimated from the colour image, not measured.
- `preview.jpg` rows: colour, lit, normal, roughness, opacity.
