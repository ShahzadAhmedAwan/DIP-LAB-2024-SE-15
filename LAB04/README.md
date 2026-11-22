# Digital Image Processing — Lab Task 04: Geometric Transformations with Custom Inputs

**Student:** Shahzad Ahmed Awan · **Roll no.:** 2024-SE-15  
**University of Azad Jammu and Kashmir · Department of Software Engineering** · Instructor: Engr. Fahad Nisar

## What is here

| File / folder | Purpose |
|---|---|
| `2024-SE-15-LAB04.ipynb` | The completed notebook (code, outputs, validation examples, checks, observations) |
| `input_image.jpg` | Input image (1376 × 768 colour photograph: courtyard with arch, blue door and red bicycle) |
| `saved_results/` | Every transformed image produced by the notebook (lossless PNG, 26 files) |
| `requirements.txt` | Python packages needed |
| `.gitignore` | Keeps virtual environments and caches out of the repository |

## The reusable function

```python
transform(image, operation, **params) -> new uint8 image
```

| Operation | Parameters |
|---|---|
| `scale` | `sx`, `sy`, `interpolation` (`nearest`, `bilinear`, `bicubic`, `lanczos`) |
| `crop` | `left`, `top`, `right`, `bottom` (integers, right/bottom exclusive) |
| `flip` | `direction` (`horizontal`, `vertical`, `both`) |
| `translate` | `tx`, `ty` (any finite pixels; + = right/down) |
| `rotate` | `angle` (any finite degrees, + = counter-clockwise), `expand` (`True`/`False`) |

Operation names are case-insensitive and the lab manual's wording is accepted too (`resize`, `scaling`, `cropping`, `flipping`, `translation`, `rotation`). Invalid images, operations or parameters raise `TransformError` with a clear message. Declared limits: output side ≤ 8192 px and output ≤ 36 000 000 pixels. Translation keeps the canvas size, so every finite offset is accepted (an offset that pushes the whole picture off the canvas returns an all-background image).

## Custom input

* **Notebook prompts** — a scripted typing session (invalid entries included and corrected) is replayed so that *Run All* never waits for the keyboard. For real `input()` prompts set `LIVE_PROMPTS = True` in the prompt cell of Part C and run it.
* **Live controls (Part C2)** — an `ipywidgets` panel: pick the operation from a drop-down, type the values, press **Apply**. Nothing is pre-filled; errors are shown under the panel and the values can be corrected. Needs JupyterLab, Jupyter Notebook or VS Code.

## How to run

```bash
python -m venv .venv            # optional; the folder is git-ignored
pip install -r requirements.txt
jupyter lab                      # open 2024-SE-15-LAB04.ipynb, then Kernel -> Restart Kernel and Run All
```
