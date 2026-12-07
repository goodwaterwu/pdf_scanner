# PDF Scanner (Web App / PWA)

A pure frontend document scanning tool for mobile and desktop devices. No backend server is required—all image processing and PDF generation run locally in the browser to protect document privacy.

## Key Features
- **Live Camera Scanning & Native Camera Fallback**: Built-in front/rear camera switching, 3×3 alignment grid, and shutter capture.
- **Automatic Paper Edge Detection**: Pure JavaScript implementation of grayscale conversion, Gaussian blur, Otsu thresholding, morphological closing, and quadrilateral fitting.
- **4-Corner Perspective Correction + 2.2× Live Magnifier**: Supports precise touch and mouse alignment with Homography perspective transformation to flatten documents.
- **Sharpening & Document Filters**: Original / Document Enhance / Grayscale / High-Contrast B&W modes, with fine-tuning for sharpness, contrast, brightness, and 90° rotation.
- **Multi-Page Organization & Re-Editing**: Freely reorder pages, return to edit filters at any time, and delete pages.
- **Flexible PDF Export & Saving**: Supports A4 / Letter / Fit-to-Image sizes with three margin options, plus Android native sharing (Web Share API), direct download, Base64 fallback download, and new-tab preview.
- **PWA Installation Support**: Once hosted over HTTPS, you can tap "Add to Home Screen" in Android Chrome to use it like an app.
