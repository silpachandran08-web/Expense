# Wiggle Party

Webcam motion games for kids on a projector. One file: `index.html`. Open it in Chrome on a laptop and allow the camera.

- How it works: each frame is shrunk to an 80x60 grid and compared with the previous frame. Cells that changed count as "motion" (see `diff` and `motionAt`). It has no hand or body tracking and no dependencies.
- Games: Balloon Pop (`balloonStep`) and Freeze Dance (`freezeStep`). All sounds are synthesized with WebAudio (`tone`).
- Tested only in headless Chromium with a fake camera. Not yet tried on a real webcam, with real kids, or in Safari.
- Ideas for next: more games, tuning sensitivity on the real room, a timer per round.
