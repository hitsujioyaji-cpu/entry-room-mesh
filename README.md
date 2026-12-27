# Entry room, rebuilt as 3D models

Walk through a small entry room in the browser: **https://hitsujioyaji-cpu.github.io/entry-room-mesh/**

The room was filmed with a DJI Osmo 360 camera and rebuilt as ordinary 3D models. Walls, doors and cushions were modelled in Blender, the dehumidifier in Plasticity, and the carved and soft objects with TRELLIS 2. The lighting was calculated once in Blender and saved as pictures, so it runs without a powerful graphics card. The mirror is live.

The same room as a Gaussian splat: [entry-room-splat](https://hitsujioyaji-cpu.github.io/entry-room-splat/)

Sizes assume a 2.03 m door and are not measured.

Drag to look. Walk with W A S D or the arrow keys, by scrolling, or with two fingers.

## Run it on your own computer

Download the repository and start any small web server in its folder, for example `python -m http.server 8000`, then open http://localhost:8000/. Opening `index.html` directly from disk does not work, because browsers block the 3D files there. Nothing is loaded from other sites.

Uses [three.js](https://threejs.org) (MIT licence, included in `lib/`).
