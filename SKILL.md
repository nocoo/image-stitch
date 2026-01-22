---
name: image-stitch
description: Stitches multiple scrolling screenshots into a single image. Supports both vertical (default) and horizontal stitching with automatic overlap detection and alignment using ORB feature matching. Use when user wants to combine sequential screenshots from scrolling content.
---

# Image Stitch Skill

Stitch multiple scrolling screenshots into one seamless image.

## Step 1: Confirm Parameters with User

Before executing, collect and confirm the following parameters using the Question tool if unclear:

### Required Parameters

1. **Source Image Path**: Directory containing images to stitch

2. **Sort Order**:
   - `filename` (default): Sort by filename ascending (1.png, 2.png, 3.png...)
   - `time`: Sort by modification time descending (newest first becomes last in sequence)

3. **Stitch Direction**: 
   - `vertical` (default): For up/down scrolling content
   - `horizontal`: For left/right scrolling content

### Disclaimer

Always show this warning to user:

```
⚠️ For best results:
• Ensure images have 20%+ overlap between consecutive frames
• Keep image dimensions similar in the stitch direction
  (e.g., similar width for vertical stitch, similar height for horizontal)
• Avoid pure solid color regions in overlap areas
```

### Confirmation

Output all parameters and ask user to confirm before executing:

```
📋 Stitch Parameters:
• Source path: <path>
• Images found: <N> files
• Sort order: <filename ascending / time descending>
• Direction: <vertical / horizontal>

⚠️ Reminder: Ensure 20%+ overlap and similar dimensions for best results.

Proceed? [Y/n]
```

## Step 2: Prepare Task Folders

After user confirms, create task folders with timestamp:

```bash
# Generate timestamp (format: YYYYMMDD_HHMMSS)
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# Create task folders
mkdir -p input/$TIMESTAMP
mkdir -p output/$TIMESTAMP
```

## Step 3: Copy and Rename Images

Copy images from source to `input/$TIMESTAMP/`, renaming by sequence order:

```bash
# Example: if sorted files are [a.png, b.png, c.png]
# Copy as: 01.png, 02.png, 03.png
```

For filename sort:
```bash
ls -1 <source_path>/*.{png,jpg,jpeg} | sort | nl -nrz -w2 | while read num file; do
    cp "$file" "input/$TIMESTAMP/${num}.png"
done
```

For time sort (newest last):
```bash
ls -1t <source_path>/*.{png,jpg,jpeg} | tac | nl -nrz -w2 | while read num file; do
    cp "$file" "input/$TIMESTAMP/${num}.png"
done
```

## Step 4: Execute Stitching

```bash
# Vertical stitching (default)
python stitch.py -i input/$TIMESTAMP -o output/$TIMESTAMP/stitched.png

# Horizontal stitching
python stitch.py -i input/$TIMESTAMP -o output/$TIMESTAMP/stitched.png --horizontal

# With debug info
python stitch.py -i input/$TIMESTAMP -o output/$TIMESTAMP/stitched.png --debug
```

## Step 5: Report Result

After stitching, report to user:

```
✅ Stitching complete!

📁 Task: $TIMESTAMP
📥 Input: input/$TIMESTAMP/ (<N> images)
📤 Output: output/$TIMESTAMP/stitched.png (<W>x<H>)
```

## Script Options

| Option | Description |
|--------|-------------|
| `-i, --input` | Input folder (images sorted by filename) |
| `-o, --output` | Output path (default: `output/stitched.png`) |
| `-H, --horizontal` | Horizontal stitching mode |
| `--no-detect` | Disable overlap detection (direct concatenation) |
| `--debug` | Show detailed matching info |

## How It Works

1. **Feature Detection**: Uses ORB to find keypoints in overlap regions
2. **Matching**: Finds corresponding points between consecutive images
3. **Offset Calculation**: 
   - Primary axis: overlap amount (how much images share)
   - Secondary axis: alignment shift (corrects misalignment)
4. **Stitching**: Places images on canvas with calculated offsets
5. **Cropping**: Trims to common region

## Requirements

- Python 3.10+
- opencv-python
- numpy

Install: `pip install -r requirements.txt`

## Limitations

- Maximum 10 images per stitch
- Images should have 20%+ overlap for reliable matching
- Works best with content-rich areas (not pure solid colors)
