[Back to the README](../README.md)

# Development

```bash
pip install -e ".[test,lint]"
python -m pytest                     # engine, files, CLI and window logic; no screen needed
ruff check . && ruff format --check . && mypy
```

The window itself is tested by driving it with a real mouse and keyboard on a virtual screen:

```bash
docker build -f tests/gui/Dockerfile -t batch-crop-gui .
docker run --rm batch-crop-gui
```

On Windows, `BATCH_CROP_GUI_TESTS=1 python -m pytest -m gui` does the same on your desktop.
The demo GIF, the window screenshot and `img/result` are recorded with
[`docs/demo/record.sh`](demo/record.sh); the cover is [`docs/images/cover.html`](images/cover.html).

## How it works

```mermaid
flowchart LR
    A[Input folder] --> B{Where does the box come from?}
    B -- "--box / --preset" --> D[Plan every picture]
    B -- "otherwise" --> C[Window: draw, adjust, Enter] --> D
    D -- "same size as the reference" --> E[Crop the box as drawn]
    D -- "other size" --> F{"--mismatch"}
    F -- "ask / stretch" --> G[Resize to the reference, crop]
    F -- "scale" --> H[Scale the box, crop]
    F -- "anchor" --> I[Move the box with the anchor, crop]
    F -- "skip" --> J[Leave it out]
    E & G & H & I --> K[Write in parallel, keep EXIF and ICC] --> L[Output folder]
```

Planning only reads the picture headers and asks its questions before anything is written, so
saying "no" or using `--dry-run` never leaves half a batch behind.

## Coming from the old script?

Everything you used still works: `python main.py --input_path … --output_path …`, the same defaults
(`img/input` → `img/result`), the same file names, JPEG quality 95, and the same size question.
Three things changed on purpose:

- Releasing the mouse no longer starts cropping right away, so you can adjust the box first.
  Press Enter (or Space, or double-click inside the box).
- The size question is asked before anything is written, instead of halfway through the batch.
- Upper-case extensions such as `.JPG` are now included, and pictures are taken in name order.
