# ASCII JSON Pointillism

Render images and 3D shapes as animated ASCII art using JSON syntax characters. Monochromatic lavender on white — at macro scale you see images, at micro scale you see `{`,`}`,`[`,`]`,`:`,`"`,`0`.

![demo](https://img.shields.io/badge/demo-live-8B8FC7)

## What's Inside

### `index.html` — Demo Page
Full editorial layout with:
- **Rotating ASCII globe** — 3D raycasted sphere with continent noise
- **9 animated card modules** — each with a unique procedural shape (blob, vortex, brain, gear, wave, bars, layers, rings)
- Serif typography (Playfair Display), tab navigation, minimal chrome
- Everything rendered from JSON characters: `{ } [ ] , : " 0 . #`

### `converter.html` — Image Pipeline
Drop any image and convert it to animated ASCII:
- **Resolution** slider (60-250 characters wide)
- **Contrast** control (gamma curve)
- **5 animation modes:** Wave, Breathe, Ripple, Glitch, Static
- **Speed** control
- Drag & drop or file upload

## Usage

```bash
# Just open in a browser
open index.html

# Or serve locally
python3 -m http.server 8080
# → http://localhost:8080
# → http://localhost:8080/converter.html
```

## Style DNA

| Element | Value |
|---------|-------|
| ASCII color | `#8B8FC7` (lavender) |
| Background | `#FFFFFF` (white) |
| Heading font | Playfair Display (serif) |
| Body font | Inter (sans-serif) |
| ASCII font | Courier New, 4-7px, bold |
| Animation | Slow, organic (~30s/revolution) |

### Character Density Ramp
```
light → heavy
[space] . , : ; " ' - ~ { } [ ] ( ) 0 1 # @
```
Characters cycle between pairs (`{`↔`}`, `[`↔`]`) based on position + time.

## Zero Dependencies

No build tools, no npm, no frameworks. Two HTML files with inline CSS and vanilla JS. Google Fonts loaded from CDN.

## License

MIT
