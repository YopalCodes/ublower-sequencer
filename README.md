# uBlower Sequencer

Live page: https://yopalcodes.github.io/ublower-sequencer/ (demo without hardware: add `?demo`).

Build a uBlower run from drag-and-drop steps (Dry baseline, Detect liquid, Vibrate, Blow dry, Wait), each with its own settings and a "then wait" timer before the next step. The page drives the XIAO nRF54L15 board over USB (Web Serial) or Bluetooth (Web Bluetooth) using the firmware's plain commands (`on`, `off`, `<Hz>`, `opto on|off`, `v on`), so the firmware needs no changes.

Sequences save in the browser automatically. With a GitHub token (Sync to GitHub panel) they are also saved to `sequences.json` in this repo, which every device loads on its first visit.

The original control page stays at https://yopalcodes.github.io/ublower-control/.
