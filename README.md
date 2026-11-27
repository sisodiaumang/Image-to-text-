# OCR Image-to-Text Conversion

A lightweight Python CLI utility and helper module that extracts text from image files using **Tesseract OCR** (`pytesseract`) and **Pillow** (`PIL`).

## Features

- **Image-to-Text Extraction:** Reads common image formats supported by Pillow (PNG, JPEG, BMP, TIFF, etc.) and extracts embedded text via Tesseract OCR.
- **Interactive CLI:** Prompts for an image path, verifies that the file exists, and prints the recognized text.
- **Reusable Helper Function:** Exposes `extract_text_from_image(image_path)` for importing into other Python scripts.

## Project Structure

```text
.
├── main.py            # OCR extraction helper and interactive CLI entry point
├── requirements.txt   # Python dependencies
└── README.md
```

## Prerequisites

1. **Python 3.11+**
2. **Tesseract OCR** (system binary required by `pytesseract`):
   - **Windows:**
     Install via winget or the [UB-Mannheim Tesseract installer](https://github.com/UB-Mannheim/tesseract/wiki), then ensure the install directory (typically `C:\Program Files\Tesseract-OCR`) is on your `PATH`:
     ```powershell
     winget install --id UB-Mannheim.TesseractOCR
     ```
   - **macOS:**
     ```bash
     brew install tesseract
     ```
   - **Linux (Ubuntu / Debian):**
     ```bash
     sudo apt update && sudo apt install tesseract-ocr
     ```

   Verify Tesseract is available:
   ```bash
   tesseract --version
   ```

## Setup

1. Clone this repository and enter the project directory:

   ```bash
   git clone https://github.com/sisodiaumang/Image-to-text-.git
   cd Image-to-text-
   ```

2. Create and activate a virtual environment:

   - **Windows (PowerShell):**

     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```

   - **macOS / Linux:**

     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. Install Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Interactive CLI

```bash
python main.py
```

When prompted, enter the path to your image file:

```text
Enter the path to the image file: sample.png
Extracted Text:
...
```

### As a Python Module

```python
from main import extract_text_from_image

text = extract_text_from_image("sample.png")
if text:
    print(text)
```

## Dependencies

Defined in [requirements.txt](requirements.txt):

- `pillow==11.0.0`
- `pytesseract==0.3.13`

## Acknowledgments

Originally adapted from [All-In-One-Python-Projects](https://github.com/king04aman/All-In-One-Python-Projects).
