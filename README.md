# QR tree

Paste a link and it grows into a small 3D tree standing on its own QR code. Fold the tree flat and the code scans; tap again and the tree grows back.

**[Try it live](https://josephnguyen010-prog.github.io/qr-tree/)**

![The tree in spring, summer, autumn and winter](docs/seasons.png)

## Features

- Opens in the current season, based on the visitor's date
- Four seasons, including a winter Christmas tree in six styles
- Animals and insects that wander around the tree, which you can pet and feed
- Turn, tilt and zoom with mouse, touch or keyboard
- Optional ambient sound, generated in the browser
- Save the tree or the QR code as a PNG
- Each link grows its own tree, and the same link always grows the same one

## Run it

Open `index.html` in a browser. There is no build step. It needs an internet connection, because the libraries and fonts load from a CDN.

## Controls

| | Mouse | Touch | Keyboard (tree focused) |
|---|---|---|---|
| Turn and tilt | Drag | Swipe | Arrow keys |
| Zoom | Scroll | Pinch | `+` and `-` |
| Slide | Right-drag or Shift-drag | Two-finger drag | |
| Reset view | Round arrow button | Round arrow button | `0` |
| Fold or grow | Click the tree | Tap the tree | `Enter` |
| Pet an animal | Click or rub it | Tap or rub it | `P` |
| Feed | Choose Feed, then click the ground or an animal | Choose Feed, then tap | `F` |

## How it works

Every leaf belongs to a dark square of the QR code. Folding moves each leaf over its square and flattens it while the camera swings overhead, so the canopy becomes the code. The scene is drawn with instanced meshes and custom shaders in a single HTML file.

## Credits

- Idea inspired by [ICQR Magic Tree](https://tree.icqr.com). This is an independent project, not affiliated with ICQR.
- [three.js](https://threejs.org) for 3D and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) for the QR codes

## License

[MIT](LICENSE)
