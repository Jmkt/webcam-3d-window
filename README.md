# Ventana 3D: your screen as a window

A 3D room behind your screen that follows your head, using only a webcam. It is one HTML file: you don't need a headset or a build step.

![A checkered 3D room whose perspective shifts as the viewpoint moves](docs/demo.gif)

*Recorded by moving the mouse. With the camera on, your head does the same job.*

**[Try the demo](https://jmkt.github.io/webcam-3d-window/)** · [Leer en español](README.es.md)

## Try it

Open the demo and tap **Just the room**. Move your head side to side, then lean in.

- **No camera?** Drag, or move the mouse.
- **3D video call:** tap **3D video call** and send the link. The other person appears inside the room without their background.

Run it locally (the camera needs `localhost` or https):

```bash
git clone https://github.com/Jmkt/webcam-3d-window.git
cd webcam-3d-window
python -m http.server 8000
```

Then open <http://localhost:8000>.

## How it works

1. **Find the eyes.** MediaPipe locates both pupils in each camera frame. The distance between them tells how far away you are.
2. **Move the viewpoint.** Each 3D point is drawn where the line from your eye to that point crosses the screen. This is called off-axis projection, and it takes four lines:

   ```js
   const project = (e, [x, y, z]) => {
     const t = e[2] / (e[2] - z);
     return [e[0] + (x - e[0]) * t, e[1] + (y - e[1]) * t];
   };
   ```

3. **Smooth it.** Heavy smoothing when you are still removes jitter. Light smoothing when you move avoids lag.

The drawing is plain Canvas 2D, without a 3D library.

## Design decisions

- **Checkered walls that darken with distance.** They were the strongest depth cue on a flat screen.
- **Two white bars on the screen plane.** When the ball passes in front of them, it looks like it leaves the screen.
- **Parallax is exaggerated 1.5×.** On a small screen, the true amount is barely visible.
- **Reduced motion is respected.** The ball stays still if your system asks for less animation.

## Tune it

These constants are at the top of the script in `index.html`:

| Constant | What it does | Default |
|---|---|---|
| `HALF_CM` | Half the height of your screen, in cm. Raise it for a laptop or monitor | `7` (phone) |
| `GAIN` | How much the parallax is exaggerated | `1.5` |
| `FOCAL` | Camera focal length, relative to the long side of the video | `0.71` |
| `DEPTH` | Depth of the room | `7` |

## Privacy

- **Head tracking runs in your browser.** The video used for it is not uploaded.
- **Calls send your camera and microphone to the other person** over WebRTC. The full video is sent, including your real background: it is removed on the receiving side.
- **PeerJS public servers** connect the two browsers, and may relay the encrypted call when a direct connection is not possible.
- **Libraries and models** load from jsDelivr and Google, so you need internet.

## Known limits

- It works for one viewer at a time.
- It assumes the camera is above the screen. A phone in landscape will look off.
- In a call, the other person is a flat image: you cannot see their side.
- Tested in desktop Chrome with simulated cameras. Reports from real phones, Safari and Firefox are welcome in [Issues](https://github.com/Jmkt/webcam-3d-window/issues).

## Credits

Built by [Jorge Veras](https://github.com/Jmkt), product designer in Santo Domingo. It uses [MediaPipe](https://github.com/google-ai-edge/mediapipe) (Apache 2.0) and [PeerJS](https://github.com/peers/peerjs) (MIT).

Released under the [MIT License](LICENSE).
