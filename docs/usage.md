[Back to the README](../README.md)

# Using batch-crop

## Install

You need Python 3.10 or newer.

```bash
pip install "git+https://github.com/NatLee/batch-crop-images.git"
```

That gives you the `batch-crop` command (`python -m batch_crop` works too).

Working from a clone, the original way still works:

```bash
git clone https://github.com/NatLee/batch-crop-images.git
cd batch-crop-images
pip install -r requirements.txt
python main.py --input_path img/input --output_path img/result
```

On a minimal Linux system the window may need OpenGL and GLib: `sudo apt install libgl1 libglib2.0-0`.

## In the window

![The crop window: the box is bright, the rest is dimmed, the status bar shows the box in pixels](images/window.jpg)

| Do this | To |
|---|---|
| Drag outside the box | draw a new box (in any direction) |
| Drag inside the box / on an edge or corner | move it / resize it |
| Arrow keys | nudge the box by 1 px; **Tab** switches to nudging the top-left or bottom-right corner |
| `[` and `]` | nudge step 1, 10 or 50 px |
| `E` | type the box as `X,Y,W,H`, then Enter |
| `R` | lock the ratio: free, 1:1, 4:3, 3:2, 16:9, 3:4, 2:3, 9:16 |
| `A` | select the whole picture |
| `+` `-` `0` | zoom in, zoom out, fit (Windows and macOS: the mouse wheel too) |
| Right or middle drag | move the picture while zoomed in |
| Enter, Space, or double-click in the box | crop every picture |
| Esc or `Q` (or close the window) | quit; nothing is written |
| `H` | show all keys |

On Linux, OpenCV's window zooms with the mouse wheel by itself; use `+` and `-` instead, because a
left drag pans that built-in zoom.

## All options

<details>
<summary><code>batch-crop --help</code></summary>

```text
usage: batch-crop [-h] [-i DIR] [-o DIR] [-r] [--ext EXT [EXT ...]] [--reference IMAGE]
                  [--box X,Y,W,H | --preset FILE] [--save-preset FILE] [--aspect W:H]
                  [--mismatch MODE] [--anchor SIDE] [--quality Q] [--skip-existing] [-n] [-j N]
                  [--quiet] [--version]

Draw a crop box on one image; every image in the folder is cropped the same way.

options:
  -h, --help            show this help message and exit

images:
  -i DIR, --input DIR, --input_path DIR
                        folder with the images to crop (default: img/input)
  -o DIR, --output DIR, --output_path DIR
                        folder for the cropped copies, created when missing (default: img/result)
  -r, --recursive       include sub-folders; the output folder gets the same sub-folders
  --ext EXT [EXT ...]   file extensions to crop, in any letter case (default: jpg jpeg png)
  --reference IMAGE     image to draw the box on and to compare sizes with (default: the first by
                        name)

crop box:
  --box X,Y,W,H         crop this box (pixels of the reference image) instead of drawing it
  --preset FILE         use a box saved earlier with --save-preset
  --save-preset FILE    save the box to FILE, to re-run the batch later without the window
  --aspect W:H          lock the box in the window to a ratio such as 16:9 or 1:1 (R in the window
                        cycles)

images of another size than the reference:
  --mismatch MODE       ask, stretch, scale, anchor or skip, explained below (default: ask)
  --anchor SIDE         for --mismatch anchor: center, top, bottom-right, ... (default: center)

output:
  --quality Q           JPEG and WebP quality, 1-100 (default: 95, the same as before)
  --skip-existing       keep files that already exist in the output folder (default: overwrite
                        them)
  -n, --dry-run         show what would be written; write nothing

running:
  -j N, --jobs N        images processed at the same time (default: 0, one per CPU core)
  --quiet               print only problems and the summary
  --version             show program's version number and exit
```

Exit codes: 0 done, 1 some pictures failed or you cancelled, 2 bad arguments or input folder.

</details>

## What is kept

- **Format and name**: `photo.jpg` becomes a cropped `photo.jpg`; PNG stays PNG.
- **Quality**: JPEG and WebP are saved at quality 95 (as before), or `--quality`.
- **Metadata**: EXIF (camera, date), the colour profile (ICC) and DPI are copied.
- **Pixels**: transparency, palettes and 16-bit depth are kept. Phone photos that are stored
  sideways are turned upright first, the way a photo viewer shows them.
- **Originals**: never touched, unless you choose the input folder as the output folder.
- **File names**: any characters work, including Chinese or Japanese names on Windows.
