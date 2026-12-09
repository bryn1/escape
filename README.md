# World Escape Room 3D

A single-file 3D escape-room game for the browser, in Swedish: pick a hero (Chloé, Hevin or
Leyla), pick a level and a maths mode (multiplication, division or mixed), then turn the 3D
camera, click the five floating objects in each room, solve the four digits they hide and open
the portal through up to 8 countries. Built with three.js (r128) + Tailwind, both loaded from
public CDNs — the game itself is one HTML file, no build step, no assets, no server code.

## Playing it

Live: <https://sibbamala.com/escape/> — or just open `index.html` in any browser (it needs
internet for the CDN libraries).

## Hosting

`hosting.yaml` at this root is what makes the vm106 portfolio host serve this repo at
`sibbamala.com/escape/`: making the repo **public** is the deploy signal (fleet design
`agent-town/infra/vm106/repo-visibility-hosting/DESIGN.md`; MC 13274 filed the publish). The
served subset is exactly `index.html`; `hosting.yaml`, this README and everything under
`.audits/`/`.tmp/` never ride the public alias.

The `gate.product_probes` block pins the four things that break this kind of game while the
page still answers 200: the WebGL renderer construction, the animation loop (its
self-reschedule **and** its `onload` bootstrap), the start button's wiring to `startGame()`,
and the raycaster that makes the objects clickable.
