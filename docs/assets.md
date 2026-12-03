# Static assets

## PWA icon inventory

The raster icons are generated from the existing app-specific vector marks in
`src/web/static/icons/icon.svg` and `icon-maskable.svg`. The original vectors
remain the design sources. The generated files preserve the cashp mark and
palette; they are derivatives, not independently approved artwork.

| Asset | Format | Dimensions | Bytes | Source |
|---|---|---:|---:|---|
| `favicon-16.png` | PNG, RGBA | 16×16 | 443 | `icon.svg` |
| `favicon-32.png` | PNG, RGBA | 32×32 | 841 | `icon.svg` |
| `icon-72.png` | PNG, RGBA | 72×72 | 2,233 | `icon.svg` |
| `icon-96.png` | PNG, RGBA | 96×96 | 2,409 | `icon.svg` |
| `icon-128.png` | PNG, RGBA | 128×128 | 2,297 | `icon.svg` |
| `icon-144.png` | PNG, RGBA | 144×144 | 4,312 | `icon.svg` |
| `icon-152.png` | PNG, RGBA | 152×152 | 4,618 | `icon.svg` |
| `icon-180.png` | PNG, RGBA | 180×180 | 5,421 | `icon.svg` |
| `icon-192.png` | PNG, RGBA | 192×192 | 3,894 | `icon.svg` |
| `icon-384.png` | PNG, RGBA | 384×384 | 11,843 | `icon.svg` |
| `icon-512.png` | PNG, RGBA | 512×512 | 16,560 | `icon.svg` |
| `icon-maskable-192.png` | PNG, RGB | 192×192 | 1,798 | `icon-maskable.svg` |
| `icon-maskable-512.png` | PNG, RGB | 512×512 | 8,530 | `icon-maskable.svg` |
| `badge-72.png` | PNG, RGBA | 72×72 | 2,233 | `icon.svg` |

The maskable marks sit inside the centered 80% safe zone and use an opaque
background. Raster exports were rendered from the SVG sources and inspected at
their intended sizes. The smallest favicon keeps the mark-only silhouette; no
text is used at micro-icon sizes.

## iOS startup images

| Asset | Format | Dimensions | Bytes | Source |
|---|---|---:|---:|---|
| `iphone-1179x2556.png` | PNG, RGB | 1179×2556 | 19,945 | cashp mark on `#282a36` |
| `iphone-1284x2778.png` | PNG, RGB | 1284×2778 | 22,337 | cashp mark on `#282a36` |

Both startup images use the existing purple and green mark centered on the
dark cashp background. They are linked from the public page head only for the
matching iOS display dimensions. The web app manifest does not reference
screenshots; those remain optional.
