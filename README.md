# Residence 202 · Durrës

An interactive apartment tour with twelve 360° viewpoints, two lighting setups and a real-time 3D walkthrough.

- Drag to look around and use the arrows or room strip to travel.
- Choose Free walk and click the floor or use WASD. Press V to walk with Noa.
- Use the sun and moon to change the lighting. Select a plus to explore finishes.
- Press M for the floor plan and H to hide or show the hotspots.

## Phone motion

[Start the phone tour](https://danjelqose1.github.io/residence-202/?motion=1) or tap **Motion** on a phone. Stand still, face the terrace and hold your phone upright and level. Tap **Enable motion** and allow access if prompted. Turn or tilt your phone to look around in either mode. Drag to fine-tune or use **Align** while facing the terrace to reset. Tap **Motion** again to stop.

Select your room in the strip, or choose **Free walk** and tap a green area on the **Floor plan** to set your virtual position. The site responds to orientation only. It does not track footsteps, use your camera or request your location. Lower your phone before moving around the actual apartment. Motion requires a supported browser and a secure context such as the HTTPS link above.

## Running locally

The tour uses WebGL 2. All runtime assets are included. Serve this directory as a static website or run `python3 -m http.server 8202 --bind 127.0.0.1` and open [the local tour](http://127.0.0.1:8202).

The finishes, room heights, lighting and coastal setting are illustrative. See the [credits](credits/) for material sources and software licenses.
