# ASCII///LAB

![ASCII///LAB share image](og.png)

Image effects that run in the browser. The home page is a small retro desktop: draggable windows, a dock of pixel icons, and a **Lab TV** that runs TEXT live and flips through the other effects. Pick one:

| Effect | What it does | Exports |
| :--- | :--- | :--- |
| **[TEXT](https://saulofilho.github.io/ascii/text/)** | Images, animated GIFs, video and webcam to ASCII art | text, PNG, animated GIF |
| **[MARBLE](https://saulofilho.github.io/ascii/marble/)** | Wrap-around contour glitch: grey-violet marble, vertical streaks in flat areas | PNG, WebM |
| **[DRIP](https://saulofilho.github.io/ascii/drip/)** | Smooth areas melt down in long colour streaks, textures turn to rainbow noise | PNG, WebM |

**Live:** https://saulofilho.github.io/ascii/

![MARBLE: a sphere over hills turned into marble contours](marble/preview.png)

---

# TEXT: image to ASCII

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

Each effect is a single `index.html` file: no build step, no framework, no dependencies. The GIF encoder is written from scratch inside the page.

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

# MARBLE: wrap-around contour glitch

A photo becomes psychedelic marble: grey-violet swirls whose contours follow the subject, and vertical colour streaks
where the photo is flat.

- **Inputs:** still images (drop, pick or paste), webcam, a built-in demo
- **Presets:** Reference, Big marble, Static, Neon contours, Rain, Clean contours
- **Export:** PNG of the frame, 4 s WebM of the animated contours; hold *original* to compare

## How it works

1. **Smooth + detail.** A light blur (the swirls are blobs, not pixel grain), plus band-pass detail
   (blur(smooth) − blur(detail radius)) × *detail*, so textures turn into dense swirls.
2. **Wrap at 256.** Each channel is multiplied by *gain* (slightly different per channel: *channel spread*) and taken
   `mod 256`, like an 8-bit overflow. Every step of brightness becomes a contour in a new hue.
3. **Posterize + desaturate.** *Levels* per channel gives hard-edged blobs; *saturation* pulls them toward grey.
4. **Streaks.** Where the local standard deviation of brightness is under *flat threshold*, each column repeats the
   colour at the top of its flat run, scaled by a random *column drift*: a vertical tear.
5. **Squash** into *floor*..*ceiling* (20..180 by default): the muddy, never-neon look.

*Gain* is the main knob: 2 = big marble, 3 = the reference look, 5+ = static. **Animate phase** shifts the wrap
offset over time, so the contours flow.

---

# DRIP: melting streaks

Smooth areas of the photo melt down the column in long colour streaks that change hue as they fall; textured areas
(foliage, rock, fabric) stay in place as rainbow noise and drip into the streaks below them.

- **Inputs:** still images (drop, pick or paste), webcam, a built-in demo
- **Presets:** Reference (red melt), Long rain, Acid, Pastel, Clean melt, Rising
- **Export:** PNG of the frame, 4 s WebM with the melt breathing; hold *original* to compare

## How it works

1. **Rainbow texture.** Each channel's own high-pass (photo − blur) is boosted by *chroma noise*, minus the grey part,
   so detail becomes colour, not contrast. R's detail is read a few px to the side and B's a few px above (*channel
   shift*), so edges get rainbow fringes. *Sharpen* adds plain detail back; then saturation, brightness, hue rotate.
2. **Where it melts.** The local standard deviation of brightness (radius 2) under *flat threshold* marks the
   smooth areas.
3. **Melt.** Going down each column (or up, with *direction*), a smooth pixel takes the colour carried from above
   instead of its own, and each channel fades at its own rate: *fade* × a per-channel weight (*fade toward* — red
   keeps R longest, so white turns pink, red, then dark) × a random factor per column (*column spread*). That is why
   neighbouring columns differ while each one is a smooth gradient. A textured pixel resets the carried colour, so
   every texture edge starts a new drip. *Leak* lets the photo seep back in.
4. **Echo.** Inside a streak, the edge above repeats as a ghost *echo gap* px lower, and fainter twice as low.

---

## Usage

Open the [live site](https://saulofilho.github.io/ascii/), or run it locally:

```bash
git clone https://github.com/saulofilho/ascii.git
cd ascii
python3 -m http.server 8000
```

Then open http://localhost:8000 and pick an effect. Opening the pages directly from disk also works, but the webcam needs `localhost` or HTTPS.

### Tips (TEXT)

- For a dense, textured look: "Texture" ramp, "Black on paper", about 100 columns, contrast around 40.
- For crisp logos and line art: "Shape" mode with the "Classic long" ramp.
- For smaller GIFs: fewer columns, a lower frame rate, or a smaller GIF font size. Monochrome themes compress much better than "Image colors".

## Browser support

Works in current Chrome, Edge, Firefox and Safari. Decoding animated GIF, WebP or APNG input needs the [`ImageDecoder`](https://developer.mozilla.org/docs/Web/API/ImageDecoder) API (Chromium-based browsers and recent Safari). Where it is missing, only the first frame is used. GIF export works everywhere.

## Project structure

```
index.html             home: retro desktop (Lab TV, effects list, read me, changelog, source, share)
text/index.html        TEXT, the whole app: markup, styles, converter, GIF encoder
marble/index.html      MARBLE, the whole app: markup, styles, effect
marble/preview.png     MARBLE's card image on the home
drip/index.html        DRIP, the whole app: markup, styles, effect
drip/preview.jpg       DRIP's card image on the home
og.png                 1200×630 share image (Open Graph / Twitter card)
favicon-32.png         browser tab icon
apple-touch-icon.png   iOS home screen icon (180×180)
icon-512.png           large icon (512×512)
.nojekyll              tells GitHub Pages to serve files as they are
README.md              this file
```

## The home page

The landing page borrows the feel of a late-90s desktop: a pastel scanline wallpaper, cream windows with striped title bars, and a dock at the bottom. Everything is drawn in the page itself, with no images beyond the effect previews.

- **Lab TV** types an animated scene as ASCII every frame (a tiny version of TEXT) and rotates through MARBLE and DRIP; channel, play/pause and *Open this effect* are in the window.
- **The Effects**, **Read me**, **Changelog**, **Source**, **Share** and **Themes** open as windows; drag them by the title bar, close with ×. The dock toggles them.
- Dock icons are 16×16 pixel maps turned into SVG at load.
- A short boot screen shows once per browser session; click to skip.
- Under 760 px wide the windows stack in a column and the dock scrolls sideways.

### Themes

The **Themes** window (dock, or the top-left tab) restyles the whole desktop as a classic computer. The choice is saved in `localStorage`; `?theme=<id>` in the URL picks one for a shared link.

| Theme | `id` | Look |
| :--- | :--- | :--- |
| Poolside | `pool` | Default: pastel scanlines, cream windows, serif titles |
| Commodore 64 | `c64` | Blue on light-blue border, inverse-video title rows, all caps; boots into a BASIC `LOAD"LAB",8,1` screen |
| Windows 1.0 | `win1` | Teal dither, blue caption bars with centred titles, system-menu box |
| Macintosh | `mac` | 1-bit: 50% grey dither, pinstriped title bars, square close box, greyscale images and icons |
| Amiga Workbench | `amiga` | Blue, white and orange; white title bars with depth gadgets |
| Green Phosphor | `phosphor` | Green monitor glow and scanlines, bracketed titles; boots into a `CATALOG` listing |

Each theme is a block of CSS variables (`--wall`, `--cream`, `--ink`, `--hl`, `--accent`, `--radius`, `--ui`, `--tv-ink`…) plus a few rules for its title bars. Lab TV reads `--tv-bg` and `--tv-ink`, and on dark themes it maps bright pixels to dense characters. Switching theme replays that theme's boot screen. Themes are homages to the look of these systems; no logos or system fonts are bundled.

## Sharing

The page ships Open Graph and Twitter card tags, so links to https://saulofilho.github.io/ascii/ unfurl with the `og.png` preview in Slack, Discord, WhatsApp, X, LinkedIn and others. The image URL in the tags is absolute, as these services require. If you fork the project, update the `og:url`, `og:image`, `twitter:image` and `canonical` URLs in each page.

## Contributing

Issues and pull requests are welcome. Keep each effect to one file with no dependencies.
