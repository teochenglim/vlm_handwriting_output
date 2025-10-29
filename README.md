# Handwriting OCR Extraction

This project demonstrates handwriting and text extraction from video content using OCR (Optical Character Recognition) technology.

## Overview

The project processes a video file to extract and analyze handwritten text from individual frames. The workflow extracts frames from the input video, analyzes each frame for handwritten content, and outputs the results in a structured JSON format.

![inputs](inputs.gif)

## Project Structure

```
.
├── inputs.mp4                          # Input video file
├── frames/                             # Extracted video frames
│   ├── frame_0001.jpg
│   ├── frame_0002.jpg
│   ├── frame_0003.jpg
│   └── ...
└── handwriting_analysis_results.json   # OCR analysis output
```

## Input

**inputs.mp4** - The source video file containing handwritten text and visual content to be analyzed.

## Processing

The video is processed through the following steps:

1. **Frame Extraction**: The video is split into individual frames at regular intervals (approximately 0.2-second intervals)
2. **OCR Analysis**: Each frame is analyzed for handwritten text content using OCR technology
3. **Result Compilation**: Analysis results are aggregated into a structured JSON output file

## Output

**handwriting_analysis_results.json** - Contains the complete analysis results with the following structure:

```json
[
  {
    "handwriting_detected": true,
    "handwritten_text": "Extracted text content",
    "confidence": 0.95,
    "frame": "frame_0006.jpg",
    "timestamp": 1.0
  }
]
```

### Output Fields

- **handwriting_detected** (boolean): Indicates whether handwriting was detected in the frame
- **handwritten_text** (string): The extracted text content (empty if no text detected)
- **confidence** (float): Confidence score of the detection (0.0 to 1.0 scale)
- **frame** (string): The corresponding frame filename from the `frames/` directory
- **timestamp** (float): Video timestamp in seconds where the frame was captured

## Frames Directory

The `frames/` directory contains all extracted images from the input video:
- Images are saved as JPEG files
- Naming convention: `frame_XXXX.jpg` (e.g., `frame_0001.jpg`)
- Each frame corresponds to an entry in the results JSON file

## Sample Results

Based on the analysis, the system successfully detected various types of content including:
- Product names and slogans (e.g., "MiniCPM-V4.5 8B - See Sharp, See Fast, See More")
- Technical descriptions (e.g., "Strong OCR & Document Parsing")
- UI elements and captions
- Mixed handwritten and printed text

## Use Cases

This project can be applied to:
- Video content analysis and indexing
- Automated transcription of handwritten notes in videos
- Educational content extraction
- Document digitization from video sources
- Accessibility enhancement for video content

## Notes

- The extraction interval can be adjusted to capture more or fewer frames per second
- Confidence scores indicate the reliability of text detection
- Empty text fields with `handwriting_detected: false` indicate frames without detectable text
- Timestamps allow for easy reference back to the original video content