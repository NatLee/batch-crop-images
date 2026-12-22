<p align="center">
  <img src="docs/images/cover.png" alt="batch-crop: draw the box once, crop the whole folder" width="100%">
</p>

# batch-crop-images

[![Test](https://github.com/NatLee/batch-crop-images/actions/workflows/test.yml/badge.svg)](https://github.com/NatLee/batch-crop-images/actions/workflows/test.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![Windows | macOS | Linux](https://img.shields.io/badge/os-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Draw a crop box once, on one picture, and every picture in the folder gets the same crop. It is made for
images that share a layout: screenshots, scans, video frames, product photos, dataset images. A window
lets you draw the box and fine-tune it to the pixel. After that you can repeat the exact same crop from
the command line, without the window.

![Drawing a box, adjusting it, locking 16:9, nudging with the arrow keys, then cropping the folder](docs/images/demo.gif)

## Why you might like it

- **Pixel-exact**: nudge the box with the arrow keys, type its numbers, or lock a ratio such as 16:9.
- **Repeatable**: save the box and crop the next batch without opening the window.
- **Handles odd sizes**: stretch, scale, anchor or skip pictures that don't match the first one.
- **Careful with your files**: originals are never changed; names and formats stay the same.

## Install

You need Python 3.10 or newer.

```bash
pip install "git+https://github.com/NatLee/batch-crop-images.git"
```

## Quick start

```bash
batch-crop -i photos -o cropped
```

1. The first picture (by name) opens in a window. Big pictures are shown smaller so they fit the screen.
2. Drag a box. Drag inside it to move it, drag an edge or a corner to resize it, and use the arrow
   keys to nudge it one pixel at a time.
3. Press **Enter**. Every picture in `photos` is cropped into `cropped`, with the same file name and
   format. The originals are not changed.

The command then prints the box, so you can crop more pictures the same way without the window:

```text
Crop box: 294,172,618,347 (x,y,width,height) on the 1280x720 reference image 1.jpg
To crop the same way without the window, add --box 294,172,618,347
```

## Documentation

| Page | What's in it |
|---|---|
| [Usage](docs/usage.md) | Running from a clone, mouse and keyboard controls, all options, what is kept from the originals |
| [Examples](docs/examples.md) | Cropping without the window, presets, pictures of different sizes |
| [Development](docs/development.md) | How it works, tests, moving from the 2019 script |

## Credits

The demo pictures are from [Free-Photos](https://pixabay.com/users/free-photos-242387) on Pixabay.
