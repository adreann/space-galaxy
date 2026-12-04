# Space Galaxy

An interactive 3D solar system floating inside a spiral galaxy, built with [Three.js](https://threejs.org/).

**Live demo:** https://adreann.github.io/space-galaxy/

![Space Galaxy on desktop](docs/screenshot-desktop.png)

## Features

- **Sun, 8 planets and the Moon** built with `THREE.SphereGeometry` and real image textures
- **Orbits:** each planet circles the sun at its own speed and spins on its axis; the Moon orbits Earth
- **Saturn's rings** with a transparent ring texture
- **Spiral galaxy** of 60,000 coloured particles in 4 arms, plus a background star field
- **Camera controls:** drag to orbit, scroll or pinch to zoom (`OrbitControls`)
- **Planet labels** on hover (or tap on touch screens)
- **Loading screen** with progress bar, plus clear error messages if WebGL, Three.js or a texture can't load
- **Responsive:** the starting camera steps back on narrow screens so every orbit fits; respects "reduce motion"

<img src="docs/screenshot-mobile.png" alt="Space Galaxy on a phone" width="260">

## Run it locally

The textures only load over `http://`, so opening `index.html` by double-clicking it shows black planets. Start any local server in this folder instead:

```bash
python -m http.server 5500
```

Then open http://localhost:5500.

## Tech

- HTML, CSS, JavaScript (ES modules, no build step)
- Three.js 0.160 from the jsDelivr CDN: `SphereGeometry`, `RingGeometry`, `Points`, `TextureLoader`, `LoadingManager`, `OrbitControls`, `Raycaster`

## Credits

Planet textures: [Solar System Scope](https://www.solarsystemscope.com/textures/) (CC BY 4.0).
