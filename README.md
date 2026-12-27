# ROOMFORM — Meta Quest 3 photo-to-3D prototype

## Run it
1. Serve this folder from an HTTPS site (or localhost for desktop testing).
2. Open the page in Meta Quest Browser.
3. Upload a JPG, PNG, or WEBP photo.
4. Adjust depth strength and object size.
5. Select **Enter Quest passthrough**, look at a surface, and press the Quest trigger to place the object.
6. Use **Export 3D model (.glb)** to save the generated mesh.

## What this prototype does
It builds a subdivided photo plane and offsets its vertices using image brightness. This gives a lightweight 2.5D depth-sculpture effect. The exported GLB contains that mesh and the original photo texture. In AR, WebXR hit testing is used to place the mesh in the room; passthrough is provided by the headset/browser.

## Important limitations
- One photo cannot reveal the back or hidden geometry of an object.
- Brightness-based depth is an artistic approximation, not AI depth estimation or full photogrammetry.
- This version does not segment the subject from its background.
- Immersive AR depends on Meta Quest Browser/WebXR support and a secure HTTPS origin. Browser support and feature availability can vary by software version.
- This is a front-end prototype; it does not upload photos to a server.
