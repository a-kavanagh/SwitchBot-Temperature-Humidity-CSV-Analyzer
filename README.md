# SwitchBot Temperature & Humidity CSV Analyzer

A lightweight, single-file, client-side web application for inspecting, merging, filtering, and visualizing temperature and humidity CSV exports from SwitchBot sensors (Meter, Meter Plus, Outdoor Meter, WoSensorTH, etc.).

All parsing and charting run **100% locally in your browser**—no data is uploaded to any server.

## Features

- **Drag & Drop Multi-File Upload** — Load one or multiple SwitchBot `.csv` exports at once.
- **Append / Merge & Deduplicate** — Combine overlapping exports into a single timeline with optional timestamp deduplication, or replace the active dataset.
- **Auto-Detection & Manual Column Mapping** — Automatically detects timestamp/date, separate time, temperature (including `°C` / `°F` units), and relative humidity columns. Includes a collapsible mapping panel for custom CSV layouts.
- **Interval Detection** — Automatically calculates the median sampling interval (e.g., 15-min, 1-hour, variable).
- **Date & Time Range Filtering** — Zoom into any specific time window or jump back to the full range with one click.
- **Summary Statistics** — Displays exact High, Low, Average, Reading Count, and Time Span computed across *every* reading in the selected range.
- **Interactive HTML5 Canvas Charts** — Crisp, responsive charts with peak-preserving downsampling for large files and hover/touch tooltips.
- **Unit & Visibility Toggles** — Switch between `°C` and `°F` on the fly. Humidity summary cards and chart are **hidden by default** and can be toggled on via the **Show Humidity** switch in the header.
- **Zero Dependencies** — Everything is self-contained in a single HTML file (`switchbot_analyzer.html`).

## Quick Start

1. Download or clone this repository.
2. Open `switchbot_analyzer.html` directly in any modern web browser.
3. Click **Select CSV File(s)** or drag and drop your SwitchBot CSV export(s) onto the upload area.

## Sample Data

If you want to test the analyzer right away, click **Download Sample Data** inside the app or download the sample file directly from GitHub:

- [`InsideCoop_e4484023ae355c47_20260101_20261223.csv`](https://github.com/a-kavanagh/SwitchBot-Temperature-Humidity-CSV-Analyzer/blob/main/InsideCoop_e4484023ae355c47_20260101_20261223.csv)

## Supported CSV Formats

- Standard UTF-8 (with or without BOM), CRLF/LF/CR line endings, and quoted fields.
- Combined timestamp columns (`YYYY-MM-DD HH:mm:ss`, `MM/DD/YYYY`, `DD/MM/YYYY`, optional `AM/PM`) or separate `Date` and `Time` columns.
- Temperature columns labeled with `temp`, `temperature`, `°C`, `°F`, `℃`, `℉`, etc.
- Humidity columns labeled with `hum`, `humidity`, `RH`, or `%`.

## Privacy

This tool is built with pure HTML, CSS, and vanilla JavaScript. Your CSV files are read using the browser's File API and never leave your device.