# digitarea-assets

CC0 3D assets used by demo scenes on `https://dev.digitarea.org`.

## Files

| File | Source | Triangles | Textures | Size |
|---|---|---|---|---|
| `tree/realistic-christmas-tree-4k.glb` | Grab3D «Realistic Christmas Tree» (CC0-1.0, AI-assisted, Meshy + Blender cleanup) | 800 000 | 4096 px | 39.8 MB |
| `tree/realistic-christmas-tree-light-1k.glb` | same model, light export | 400 000 | 1024 px | 19.1 MB |

- Source page: https://grab3d.com/models/nature/realistic-christmas-tree/
- Dimensions: 1.429 × 1.312 × 1.998 m (real-world scale, origin at base)
- License: CC0-1.0 (public domain dedication)
- Re-hosting is needed because grab3d.com does not send `Access-Control-Allow-Origin`, so the model cannot be fetched by the cross-origin Three.js player on dev.digitarea.org. `raw.githubusercontent.com` serves these files with `Access-Control-Allow-Origin: *`.
