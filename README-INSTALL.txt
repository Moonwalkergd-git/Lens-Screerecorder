LENS PLUS — CHROMEBOOK INSTALLATION

This package is an installable Progressive Web App (PWA), not a Windows .exe or ChromeOS .crx.

IMPORTANT: A PWA must be served from HTTPS (or localhost) for installation and screen capture. Opening index.html directly from Downloads will run as a webpage but will NOT install the app or enable the service worker.

EASIEST SETUP
1. Upload the contents of this folder to a static HTTPS host (for example, a GitHub Pages site you control). Keep index.html, manifest.webmanifest, sw.js, and the icons folder together.
2. Open the HTTPS site in Chrome on your Chromebook.
3. Use the Install app button if Chrome offers it, or open Chrome's ⋮ menu and choose Install page / Install Lens Plus.
4. Launch Lens Plus from the Chromebook app launcher.

LOCAL TEST
If you have a local web server available, serve this folder from localhost. Do not use file:// URLs for PWA installation.

SCREEN-SHARING NOTE
The Chrome/ChromeOS screen-capture indicator and permission picker are controlled by the operating system/browser and cannot be hidden by a PWA. Installing Lens gives it a standalone app window, but does not bypass those protections.

RECORDING NOTE
Screen capture support varies by browser, device, and selected source. Test a short recording first. Large recordings use device memory; save clips regularly.
