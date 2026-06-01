# AIO Construction

AIO Construction is a proposed all-in-one field productivity app for construction professionals who need blueprint tools, construction math, document scanning, and measurement takeoff support in one place.

## Product Vision

Build a mobile-first construction companion that lets users scan plans, calibrate blueprint scale, calculate measurements in feet and inches, add dimensions directly from prints, and export editable PDF markups for estimating, planning, and field work.

## Core Features

### 1. Blueprint Scaling

* Import blueprints from camera scans, PDFs, images, cloud storage, or email attachments.
* Calibrate scale by selecting a known reference length on the plan.
* Support common architectural and engineering scales, including:
  * 1/8" = 1'-0"
  * 1/4" = 1'-0"
  * 1/2" = 1'-0"
  * 3/4" = 1'-0"
  * 1" = 10'
  * Custom scale ratios
* Measure lines, areas, perimeters, and counts from the calibrated blueprint.
* Save multiple calibrated sheets inside one project.

### 2. Feet/Inches Math

* Add, subtract, multiply, and divide measurements in feet, inches, and fractions.
* Convert between decimal feet, inches, fractions, meters, centimeters, and millimeters.
* Support construction-friendly fraction rounding, such as nearest 1/16", 1/8", or 1/4".
* Keep a calculation history that can be attached to a project or measurement takeoff.

### 3. Blueprint Scanner to Editable PDF

* Scan paper plans using the device camera.
* Auto-detect page edges, crop, straighten, deskew, and improve contrast.
* Run OCR to detect printed labels, dimensions, room names, and notes.
* Convert scanned blueprints into editable PDF files with selectable text and markup layers.
* Let users add, edit, move, and delete annotations after scanning.
* Export edited PDFs for sharing with contractors, clients, inspectors, or estimators.

### 4. Scientific Calculator

* Include a standard and scientific calculator mode.
* Support trigonometry, square root, powers, percentages, ratios, slope, pitch, and angle calculations.
* Provide construction shortcuts for:
  * Rise/run
  * Roof pitch
  * Stair layout
  * Area and volume
  * Concrete yardage
  * Board feet
  * Material waste percentage

### 5. Measurement Takeoff From Prints

* Tap or draw over blueprint elements to collect measurements.
* Add multiple measurements together from the print automatically.
* Group measurements by trade, material, room, floor, sheet, or custom label.
* Generate summary totals for linear feet, square feet, cubic yards, counts, and custom units.
* Export takeoff results to PDF, CSV, spreadsheet, or estimating software.

## Suggested User Flow

1. **Create a project** with name, address, client, trade, and due date.
2. **Import or scan blueprints** into the project.
3. **Clean up scanned pages** with crop, deskew, contrast, and OCR.
4. **Set blueprint scale** using a known printed dimension or preset scale.
5. **Measure directly on the plan** using line, polyline, area, count, and annotation tools.
6. **Use feet/inches math** or the scientific calculator for field calculations.
7. **Review totals** grouped by sheet, trade, room, material, or custom category.
8. **Export editable PDFs and takeoff summaries** for sharing or estimating.

## Recommended App Modules

| Module | Purpose |
| --- | --- |
| Project Dashboard | Organize jobs, sheets, scans, calculations, and exports. |
| Plan Viewer | Display PDFs/images with zoom, pan, layers, annotations, and measurements. |
| Scale Manager | Store preset/custom scales and calibration references per sheet. |
| Scanner/OCR | Capture paper plans and convert them into searchable, editable PDFs. |
| Measurement Engine | Calculate distances, areas, perimeters, counts, and grouped totals. |
| Feet/Inches Calculator | Handle construction measurement arithmetic and conversions. |
| Scientific Calculator | Provide advanced math and construction-specific formulas. |
| Export Center | Export PDFs, takeoff reports, CSV files, and project archives. |

## MVP Scope

The first version should focus on the highest-value workflow: importing a plan, setting scale, measuring from the print, doing construction math, and exporting a usable report.

### MVP Must-Haves

* Project creation and local project storage.
* PDF/image blueprint import.
* Manual scale calibration from a known dimension.
* Line measurement, area measurement, and count tools.
* Feet/inches calculator with fraction support.
* Measurement list with automatic totals.
* Basic PDF export with annotations and measurement summary.

### MVP Nice-to-Haves

* Camera blueprint scanning.
* OCR text recognition.
* Editable PDF text layer.
* Scientific calculator mode.
* Cloud backup and team sharing.

## Future Enhancements

* AI-assisted plan symbol detection.
* Automatic dimension recognition from printed plan text.
* Trade-specific takeoff templates for framing, drywall, concrete, roofing, plumbing, electrical, and flooring.
* Integrations with estimating, accounting, and project management tools.
* Offline-first sync for jobsites with limited connectivity.
* Collaboration features with comments, assigned tasks, and revision tracking.

## Technical Direction

A practical implementation could use:

* **Frontend:** React Native or Flutter for iOS and Android.
* **PDF/Plan Rendering:** PDF.js, PSPDFKit, Apryse, or a native PDF SDK.
* **Scanner Pipeline:** Camera capture, edge detection, perspective correction, image enhancement, and OCR.
* **OCR:** Apple Vision, Google ML Kit, Tesseract, or a cloud OCR provider.
* **Measurement Engine:** Custom geometry layer that maps screen coordinates to real-world units using calibrated scale.
* **Storage:** Local SQLite for offline projects plus optional cloud sync.
* **Exports:** PDF annotation flattening, editable PDF layers, CSV, and spreadsheet generation.

## Key Design Principles

* **Jobsite speed:** Tools should work quickly with gloves, poor lighting, and limited connectivity.
* **Accuracy first:** Every measurement should show its scale source and rounding mode.
* **Offline capable:** Core measuring and calculator features should work without internet.
* **Simple exports:** Users should be able to send clean PDFs and summaries without extra formatting work.
* **Trade flexible:** The app should support general contractors and specialty trades without forcing one workflow.

## Open Product Questions

* Should the first release target mobile only, tablet first, or include a web app?
* Should editable PDF generation be local-only or cloud-assisted?
* Which trades should receive specialized templates first?
* What export formats are most important for the target users?
* Should collaboration be real-time or based on shared project files?
