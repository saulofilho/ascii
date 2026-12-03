# ASCII///LAB

![ASCII///LAB share image](og.png)

Turn images, animated GIFs, video and your webcam into ASCII art, right in the browser, and export the result as text, PNG or an **animated GIF**.

**Live demo:** https://saulofilho.github.io/ascii/

```
                        ,0000000000,     0    000X   0000 000 00
                     00000000BB@@@@BB00 000  00    A0   c  0   0
                   000000BB@QQWWMMMMMWQBB 02  z000 00      0   0
                 000000B@QQWM##UU$$$$$U0MQ00 0   0A 00  z  0   0
                000000B@QWM#UU$AXXZ2772XAUM@
               000000B@QWM#U$AXZ2zci;::;i2A#Q
              000000B@QWM#U$AXZ7vi;,     .vA#@
              00000B@QWM#UU$AX2vi;,       ,7$W
             000000B@QWM#U$AXZ7vi;,       .zAMB
             000000B@QWM#U$AXX2zcr:.      r7$M@
             000000B@QWM#UU$AXZ7vcr;,,.,:rzXUMB
             000000B@@QWM#U$AAXZ7zvciiicv7X$#Q0
             0000000B@QWWM#U$$AXXZ22772ZXA$#W@B
              0000000B@QWWM##U$$AAAXXAAA$U#W@0
              c0000000B@QQWMM##UUU$$$UU##WQ@0c
               00000000BB@QQWWMMMM#MMMMWQ@B00
                200000000BB@@QQQQQQQQQ@@B007
```

<sub>The built-in demo at 64 columns, brightness mode.</sub>

It is a single `index.html` file: no build step, no framework, no dependencies. The GIF encoder is written from scratch inside the page.

---

## Features

- **Inputs**
  - Still images (drag and drop, file picker, or paste with Cmd/Ctrl+V)
  - Animated GIF, WebP and APNG: every frame is decoded and converted
  - Video files (mp4, mov, webm) play in a loop, converted live
  - Webcam, mirrored, converted live
  - A built-in animated demo, so you can test without any file
- **Two conversion modes**
  - **Brightness**: the classic method; each cell's average luminance picks a character from the ramp
  - **Shape**: each cell is compared against the rendered bitmap of every character, and the closest match wins. Edges and contours come out much sharper
- **Tone controls**: brightness, contrast, gamma, auto contrast (1% histogram clip) and invert
- **Character ramps**: texture (dense, organic), classic 70-char, short 10-char, Unicode blocks, binary, or your own characters. Custom ramps are sorted automatically by measured ink density, so any set of characters works
- **Floyd–Steinberg dithering** on the ramp scale, for smoother gradients
- **Color themes**: black on paper, green terminal, white on black, or the original image colors per character
- **Export**
  - Copy the ASCII as plain text
  - Download a PNG
  - Record an **animated GIF**, with duration, frame rate and font size controls

## How it works

1. **Grayscale.** Each pixel becomes a luminance value: `0.299 R + 0.587 G + 0.114 B`.
2. **Grid.** The image is resized so that one pixel equals one character cell. A monospace character is taller than it is wide, so the row count is multiplied by the measured character aspect ratio (about 0.6). Without that the picture comes out stretched.
3. **Tone.** Auto contrast, then contrast, brightness and gamma are applied to the luminance.
4. **Ramp.** Each character in the ramp is rendered to a small canvas and its ink coverage is measured. The ramp is sorted from most ink to least.
5. **Mapping.**
   - *Brightness mode:* luminance `0..1` maps to an index in the ramp. Dark pixels get dense characters like `M W @ #`, light pixels get `. , :` or a space.
   - *Shape mode:* each cell is sampled at 6×12 and compared, by sum of squared differences, against the 6×12 bitmap of every character in the ramp.
6. **Display.** The text goes into a `<pre>` with a monospace font and `line-height: 1`. On dark themes the mapping is flipped, so bright areas become dense characters.

### GIF export

The page draws each ASCII frame to a canvas, quantizes it, and encodes a GIF89a file in JavaScript:

- **Palette:** monochrome themes use 16 shades between the background and ink colors, which keeps the antialiasing. The color theme uses a fixed 256-color RGB 3-3-2 palette.
- **Compression:** standard variable-length LZW (up to 12-bit codes) with clear codes when the table fills.
- **Looping:** a NETSCAPE2.0 extension makes the GIF loop forever.

Frames are captured in real time at the chosen frame rate. A still image produces a single-frame GIF. When the input is an animated GIF, the duration is set to the GIF's own length.

## Usage

Open the [live demo](https://saulofilho.github.io/ascii/), or run it locally:

```bash
git clone https://github.com/saulofilho/ascii.git
cd ascii
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly from disk also works, but the webcam needs `localhost` or HTTPS.

### Tips

- For a dense, textured look: "Texture" ramp, "Black on paper", about 100 columns, contrast around 40.
- For crisp logos and line art: "Shape" mode with the "Classic long" ramp.
- For smaller GIFs: fewer columns, a lower frame rate, or a smaller GIF font size. Monochrome themes compress much better than "Image colors".

## Browser support

Works in current Chrome, Edge, Firefox and Safari. Decoding animated GIF, WebP or APNG input needs the [`ImageDecoder`](https://developer.mozilla.org/docs/Web/API/ImageDecoder) API (Chromium-based browsers and recent Safari). Where it is missing, only the first frame is used. GIF export works everywhere.

## Project structure

```
index.html             the whole app: markup, styles, converter, GIF encoder
og.png                 1200×630 share image (Open Graph / Twitter card)
favicon-32.png         browser tab icon
apple-touch-icon.png   iOS home screen icon (180×180)
icon-512.png           large icon (512×512)
.nojekyll              tells GitHub Pages to serve files as they are
README.md              this file
```

## Sharing

The page ships Open Graph and Twitter card tags, so links to https://saulofilho.github.io/ascii/ unfurl with the `og.png` preview in Slack, Discord, WhatsApp, X, LinkedIn and others. The image URL in the tags is absolute, as these services require. If you fork the project, update the `og:url`, `og:image`, `twitter:image` and `canonical` URLs in `index.html`.

## Contributing

Issues and pull requests are welcome. Keep it to one file with no dependencies.
