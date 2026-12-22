[Back to the README](../README.md)

# Examples

The examples use the demo pictures in [`img/input`](../img/input): two are 1280×720, one is 1280×853.

## Crop without the window

```bash
batch-crop -i img/input -o cropped --box 294,172,618,347 --mismatch stretch
```

```text
Input:  /home/me/batch-crop-images/img/input  (3 images)
Output: /home/me/batch-crop-images/cropped
Crop box: 294,172,618,347 (x,y,width,height) on the 1280x720 reference image 1.jpg
written     cropped/1.jpg
written     cropped/2.jpg
written     cropped/3.jpg  (stretched from 1280x853 to 1280x720)
Done in 0.1 s: 3 written, 0 skipped, 0 failed.
```

## Save the box, reuse it later

```bash
batch-crop -i img/input -o cropped --save-preset box.json      # draw once, save the box
batch-crop -i more-pictures -o cropped --preset box.json        # same box, no window
```

The preset is plain JSON: the box and the size of the picture it was drawn on.

```json
{
  "format": "batch-crop-preset",
  "version": 1,
  "box": {"x": 294, "y": 172, "width": 618, "height": 347},
  "reference_size": {"width": 1280, "height": 720}
}
```

## Pictures of different sizes

The box is drawn on one picture, the *reference* (the first by name, or `--reference FILE`).
`--mismatch` decides what happens to pictures of another size:

| `--mismatch` | What happens | Output size |
|---|---|---|
| `ask` (default) | asks for each picture; yes = `stretch`, no = stop before writing anything | box size |
| `stretch` | resizes the picture to the reference size, then crops | always the box size |
| `scale` | scales the box with the picture: the same part of every picture | grows and shrinks |
| `anchor` | keeps the box's pixel size and its distance to `--anchor` (center, top, bottom-right, …) | always the box size |
| `skip` | leaves those pictures out | — |

Try them with `--dry-run`, which shows the plan and writes nothing:

```bash
batch-crop -i img/input -o cropped --box 294,172,618,347 --mismatch scale --dry-run
```

```text
would write cropped/1.jpg
would write cropped/2.jpg
would write cropped/3.jpg  (scale: box 294,204,618,411 on 1280x853)
Dry run: 3 would be written, 0 skipped, 0 failed. Nothing was written.
```

`anchor` suits screenshots of windows that changed size: anchor to the side your area is attached to.

```bash
batch-crop -i screenshots -o panels --box 960,0,320,720 --mismatch anchor --anchor top-right
```

## More

```bash
batch-crop -i photos -o cropped --aspect 1:1          # open the window with the ratio locked to a square
batch-crop -i photos -o cropped --recursive           # include sub-folders; the output mirrors them
batch-crop -i photos -o cropped --skip-existing       # keep files already in the output folder
batch-crop -i photos -o cropped --ext jpg png webp    # choose the file types (any letter case)
batch-crop -i photos -o cropped --quality 90 -j 4     # JPEG/WebP quality, 4 pictures at a time
```
