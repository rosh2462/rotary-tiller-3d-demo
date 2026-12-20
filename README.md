# Rotary tiller 3D demo

An interactive 3D product demo of a tractor-mounted rotary tiller. It runs in any modern browser with WebGL, with no plugins or app to install.

**Live demo:** https://rosh2462.github.io/rotary-tiller-3d-demo/

## What visitors can do

- Rotate, zoom and pan the textured machine (mouse, touch or keyboard)
- Switch the working width: 1.2, 1.6, 2.0 or 2.4 m. The blade count, tractor power and weight update.
- Tap the numbered hotspots to learn about each part
- Open an exploded view of the 7 main assemblies
- Run the rotor over a field
- Prepare a quote request. The form builds a summary to copy; it sends nothing.
- Use the page in English, German, French or Italian

## Direct links

Add a language and width to the link to open the demo in that state:

| Link ending | Opens |
|---|---|
| `#en-160` | English, 1.6 m |
| `#de-200` | German, 2.0 m |
| `#fr-120` | French, 1.2 m |
| `#it-240` | Italian, 2.4 m |

Example: https://rosh2462.github.io/rotary-tiller-3d-demo/#de-200

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole demo: page, 3D scene and procedural textures |
| `models/rotary-tiller-RT*.glb` | The textured model at each width, as glTF binary files for other 3D tools |
| `media/rotary-tiller-demo.mp4` | A 30-second phone-format walkthrough (720 × 1280) |
| `vendor/three.min.js` | three.js r128 |
| `fonts/Geist-Variable.woff2` | Geist font |

Everything loads from this repository, so the page works without any outside CDN.

## Run it locally

Serve the folder with any static web server, for example:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Licences

- three.js: MIT licence, see `vendor/three-LICENSE.txt`
- Geist font: SIL Open Font License 1.1, see `fonts/Geist-OFL.txt`

The tiller is a generic design made for this demo and does not represent any manufacturer's product.
