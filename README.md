# Hand Lab

**Teach atoms with your hands and an ordinary webcam.** Pinch an electron, carry it to a shell and let go. Pull an alpha particle out of a uranium nucleus. Throw two molecules together and see whether they react.

Made for GCSE chemistry and physics, following AQA conventions. It is not endorsed by AQA.

![Placing the electrons of sodium, one at a time](docs/electrons.png)

## Try it

**[Open Hand Lab](https://ku2simple.github.io/hand-lab/)** in Chrome or Edge.

To use it without the internet, choose **Download for offline use** on that page. You get one file, with nothing to install and no account.

Choose **Start camera**, allow the camera, and stand about 1 metre away with light in front of you. Everything also works with a mouse, pen or touchscreen. It is not designed for phones.

The [teacher guide](docs/teacher-guide.pdf) has the hand movements, lesson ideas and fixes for common problems.

## What you can teach

| Page | What it does |
|---|---|
| Atomic structure | Build or take apart any of the first 20 elements, and compare isotopes |
| Ions and energy levels | Remove, add or excite electrons |
| Radioactive decay | Alpha, beta and gamma, with the nuclear equation written underneath |
| Mystery atom | Work out the element from clues |
| Ionic and covalent bonding | Transfer or share electrons step by step |
| Activation energy | Weak and strong collisions beside a live reaction profile |

Turn on **Predict first** and answers stay hidden until you choose Reveal.

![Uranium-238 has become thorium-234](docs/decay.png)

## Privacy

The camera picture is processed on your own computer. It is not recorded or sent anywhere.

## Changing it

Everything except the hand tracking is in [`index.html`](index.html), as plain HTML and JavaScript. Each topic is an object added with `HandLab.add({...})`, with `tiles`, `update` and `draw` functions.

The `engine` folder holds MediaPipe Hands, compressed and split into parts. To try your changes, run `python3 -m http.server` in this folder and open `http://localhost:8000`.

Found a mistake in the science, or have an idea for a topic? Please open an issue.

## Credits

Designed by a physics teacher and built with help from [Claude](https://claude.ai), an AI assistant. Hand tracking by [MediaPipe Hands](https://www.npmjs.com/package/@mediapipe/hands) (Google). Inspired by [barehands](https://github.com/jaredrhod/barehands).

Hand Lab is shared under [CC BY-SA 4.0](LICENSE.md). MediaPipe Hands is under the [Apache License 2.0](LICENSE-MediaPipe.txt).
