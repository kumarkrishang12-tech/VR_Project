# NEXUS VISION — Mobile Spatial AR Prototype

This upgrade keeps the original NEXUS virtual-room interface and adds an immersive WebXR AR mode for compatible Android phones. Eye tracking is not included.

## Main capabilities

- Rear-camera AR passthrough supplied by the browser's immersive AR session.
- ARCore-powered 6DoF motion tracking through WebXR on supported Android devices.
- Centre reticle and real-world hit testing for surface placement.
- 3D spatial panels for Browser, YouTube, Search, Clock, Notes, Keyboard and a NEXUS panel.
- Select a panel, move it to another detected surface, remove it, or open its full app in the original NEXUS workspace.
- WebXR anchors when exposed by the browser; persistent-anchor restore is attempted only when the browser supports the persistent-anchor API.
- Original non-AR workspace remains available as a fallback, including camera passthrough, 3DoF orientation tracking, draggable/resizable windows and local notes/layout storage.

## Run on the Moto G60

1. Keep the file named exactly `index.html` (lowercase).
2. Host it on an HTTPS site, such as your GitHub Pages site. WebXR AR requires a secure context.
3. On the phone, use an up-to-date Chrome for Android browser.
4. Make sure Google Play Services for AR is installed and enabled.
5. Open the HTTPS page and press **Enter real AR**.
6. Allow the AR/camera prompt. Move the phone slowly so ARCore can understand the room.
7. Choose a panel type and press **Place screen** while the reticle is over a surface.
8. Select a placed panel by tapping it in AR. Use **Move selected**, **Remove**, or **Open app** as needed.

The official Google ARCore supported-device list includes **Motorola moto g(60)**. Feature availability still depends on the installed Android version, Play Services for AR, browser build and runtime permissions.

## Important limitations

- This is a browser-based prototype, not an installed native Android application.
- The immersive AR mode needs a WebXR-compatible browser, HTTPS and Google Play Services for AR.
- ARCore hit testing and anchors provide room-relative positioning. Plane detection is requested as an optional feature and plane counts are shown when the browser exposes them; this is not a complete textured room mesh.
- If the browser does not expose anchors, the fallback keeps panels in the tracked local coordinate space for the current AR session only.
- Cross-session physical persistence is attempted only if the runtime exposes persistent anchors. Otherwise, physical placements reset when the AR session ends. The original virtual-room layout remains locally saved separately.
- 3D panels are spatial launch cards/previews. The full browser, YouTube, search, clock, notes and keyboard interfaces open in the original NEXUS workspace using **Open app**; those live app interfaces are not yet rendered as interactive textures inside the 3D panels.
- Three.js is loaded from jsDelivr, so the first AR launch requires an internet connection.

## Safe testing

Test handheld first, in a clear, stationary space. Do not walk around while the phone is mounted over your eyes. Keep the camera unobstructed, use a secure purpose-made holder, and stop if you feel eye strain, dizziness or discomfort.

## Technology references

- Google ARCore supported devices: https://developers.google.com/ar/devices
- Google WebXR / ARCore overview: https://developers.google.com/ar/develop/webxr
- WebXR requirements: https://developers.google.com/ar/develop/webxr/requirements
- Three.js: https://threejs.org/
