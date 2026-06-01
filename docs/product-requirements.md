# Product Requirements: AIO Construction App

## Problem Statement

Construction users often switch between separate apps for blueprint viewing, scaling, measurement takeoff, PDF scanning, feet/inches math, and scientific calculations. This slows down estimating and field work, especially when users need to add multiple measurements from prints and share clean results quickly.

## Target Users

* General contractors
* Estimators
* Superintendents
* Foremen
* Architects and designers reviewing field conditions
* Trade contractors such as framing, drywall, concrete, flooring, roofing, plumbing, HVAC, and electrical teams

## Primary Use Cases

### Blueprint Scale and Measure

A user imports a blueprint, sets the scale from a known dimension, draws measurements over the plan, and receives accurate real-world totals.

### Add Measurements From Print

A user selects multiple measured segments on a plan and groups them into one total, such as total wall length, baseboard length, pipe run, conduit run, or roof edge length.

### Scan and Edit Blueprint PDF

A user scans a paper blueprint, corrects distortion, recognizes printed text, and exports a cleaned editable PDF with markup and measurement layers.

### Construction Math

A user calculates feet/inches measurements, fractions, area, volume, slope, pitch, stair dimensions, or material quantities without leaving the project.

## Functional Requirements

### Projects

* Users can create, rename, duplicate, archive, and delete projects.
* Projects can store sheets, scans, measurements, calculations, notes, and exports.
* Projects should be available offline after creation or download.

### Blueprint Import

* Users can import PDF files and common image formats.
* Users can organize sheets by name, sheet number, discipline, and revision.
* Users can rotate, reorder, duplicate, and delete sheets.

### Blueprint Scanner

* Users can capture a plan from the camera.
* The scanner should detect edges and correct perspective.
* The scanner should apply grayscale, black-and-white, and contrast enhancement modes.
* OCR should produce searchable/selectable text where supported.
* Users can export the scanned result as an editable PDF with text and annotation layers.

### Scale Calibration

* Users can select a preset scale or define a custom scale.
* Users can calibrate by drawing over a known dimension and entering the real-world value.
* Each sheet can store its own scale.
* The app should warn users when a sheet has no scale or when calibration confidence is low.

### Measurement Tools

* Users can create line, polyline, area, perimeter, count, and note annotations.
* Measurements should display values in feet/inches, decimal feet, inches, metric units, or custom units.
* Users can assign labels, colors, categories, rooms, trades, and materials.
* Users can add selected measurements together and view grouped totals.
* Users can edit or delete measurements without damaging the original plan.

### Feet/Inches Calculator

* Users can add, subtract, multiply, and divide feet/inches/fraction values.
* Users can convert between fractions and decimals.
* Users can choose rounding precision.
* Calculation history can be saved to a project.

### Scientific Calculator

* Users can access trigonometric, exponent, square root, percentage, and ratio functions.
* Construction helpers should support slope, pitch, stair, area, volume, concrete, board-foot, and waste calculations.

### Exporting

* Users can export annotated PDFs.
* Users can export measurement summaries as PDF, CSV, or spreadsheet-compatible files.
* Exports should include project name, date, sheet names, scale, measurement groups, totals, and notes.

## Non-Functional Requirements

* Core measuring and calculator tools should work offline.
* Measurements should remain accurate when zooming, rotating, or panning.
* The app should preserve original imported plans and store markups separately.
* Large blueprint files should remain responsive on modern tablets.
* The product should clearly indicate scale, unit, and rounding settings for every measurement.

## MVP Acceptance Criteria

* A user can create a project and import a PDF or image plan.
* A user can calibrate a sheet scale from a known dimension.
* A user can measure lines and areas on the plan.
* A user can add multiple measurements together into a labeled total.
* A user can perform feet/inches math with fractions.
* A user can export an annotated PDF and measurement summary.

## Suggested Milestones

1. **Foundation:** Project storage, plan import, plan viewer, and navigation.
2. **Scale and Measure:** Calibration, geometry tools, unit conversions, and measurement list.
3. **Construction Math:** Feet/inches calculator, scientific calculator, and saved calculation history.
4. **Exports:** Annotated PDF export, CSV/spreadsheet summaries, and project reporting.
5. **Scanning and OCR:** Camera scanner, image cleanup, searchable/editable PDF generation.
6. **Advanced Takeoff:** Grouping, templates, automatic totals, and trade-specific workflows.
