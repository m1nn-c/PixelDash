# Pixel Dash

Pixel Dash 3D: a 10-level realistic-lit 3D platformer by m1nn-c (Three.js bundled, pipes to underground/underwater rooms, swimming, two bosses, ice, ceiling spikes). One static file, no build step.

## Deploy to Vercel
- CLI: `npx vercel --prod` from this folder
- Or push to GitHub, then Import Project at vercel.com/new (Framework Preset: Other, no build command, no output directory)

## Controls
Arrows or A/D move · M mute music · Down/S enter a pipe (stand on top) · · Space/Up/W jump (hold for higher) · Shift run · X fire (with flower) · Enter/tap to continue. Touch buttons appear on phones.

## Files to upload
index.html, three.min.js (3D engine), peerjs.min.js (multiplayer), vercel.json, README.md. All five must sit in the same folder.

## Multiplayer
Main menu: Multiplayer, then Host a game (shows a 4-letter code). Friends choose Join a game and type the code. Up to 8 players, 5 shared lives: if one player dies, everyone dies. Rooms use WebRTC through the free public PeerJS signaling server, so you need no backend. Some strict networks (school/corporate Wi-Fi) can block WebRTC.
