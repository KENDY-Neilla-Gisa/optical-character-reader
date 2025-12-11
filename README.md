
# Optical Character Recognition (OCR) Tool

A modern Python application that converts images of printed text into machine-encoded text using PyTesseract and OpenCV. This tool features an intuitive graphical interface built with PyQt5 for seamless text extraction from both static images and live camera input.

## ✨ Features

- **Flexible Input Sources**
  - Load images directly from your device
  - Capture text using your computer's camera in real-time
  - Save camera frames for further processing

- **Smart Text Detection**
  - Select specific regions of interest (ROI) with click-and-drag
  - Process entire images or just selected areas
  - Preview detected text with bounding box overlays

- **Image Processing**
  - Automatic image preprocessing for better OCR accuracy
  - Grayscale conversion
  - Adaptive thresholding
  - Noise reduction

- **User-Friendly Interface**
  - Clean, modern GUI built with PyQt5
  - Real-time text extraction display
  - Intuitive controls and visual feedback

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- Tesseract OCR engine
- Required Python packages (see Installation)

### Installation

1. **Install Tesseract OCR**:
   - **Windows**: Download and install from [Tesseract GitHub](https://github.com/tesseract-ocr/tesseract)
   - **macOS**: `brew install tesseract`
   - **Linux (Debian/Ubuntu)**: `sudo apt install tesseract-ocr`

2. **Install Python Dependencies**:
   ```bash
   pip install pyqt5 opencv-python pytesseract pillow numpy
   ```

### Running the Application

```bash
python ocr_gui_pyqt5_app.py
```

## 🎥 Demonstration

1. Launch the application
2. Load an image or use the camera feed
3. (Optional) Select a region of interest
4. Click "Run OCR" to extract text
5. View and copy the recognized text

## 📝 Notes

- For best results, ensure good lighting and clear text in your images
- The application may require configuration of the Tesseract path in the code if not in system PATH
- Processing time may vary based on image size and system performance

## 📄 License

This project is open source and available under the MIT License.

---
*Created with ❤️ for efficient text extraction*


