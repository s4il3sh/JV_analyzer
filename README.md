# JV Analyzer – Perovskite Solar Cell Analysis

A browser-based tool for analyzing and comparing current density–voltage (J–V) measurements of solar cells. Designed for multi-pixel and multi-device analysis, it extracts key photovoltaic parameters, visualizes J–V characteristics, and performs diode-model fitting for both illuminated and dark measurements.

## Features

- **Multi-file analysis:** Upload multiple `.csv` or `.txt` files simultaneously.
- **Multi-pixel analysis:** Analyse multiple current-density columns from a single measurement file.
- **Photovoltaic parameters:** Extract PCE, FF, Jsc, Voc, Pmax, Vmp, Jmp, Rs, and Rsh.
- **J–V visualization:** Interactive J–V and power-density plots.
- **Hysteresis analysis:** Compare forward and reverse scans and calculate hysteresis indices.
- **Dark J–V analysis:** Extract diode parameters using 1-diode, 2-diode, and Cheung models.
- **Light J–V fitting:** Fit illuminated curves using a one-diode model.
- **Data comparison:** Compare devices, pixels, temperatures, measurement conditions, and files.
- **Interactive controls:** Customize curve visibility, plot grouping, and analysis settings.
- **CSV export:** Download extracted analysis results.
- **Dark/light themes:** Switch between dark and light interfaces.

## Input Format

Supported file formats:

- `.csv`
- `.txt`

Comma-separated and tab-separated data are supported.

Required data:

- One Voltage (V) column.
- One or more Current Density (mA/cm²) columns.

The application also supports current columns, with device area used to convert current into current density.

## How to Use

1. Download `jv-analyzer_10_mutipixel.html`.
2. Open the HTML file in a modern web browser.
3. Upload one or multiple measurement files.
4. Select the appropriate voltage and current-density columns.
5. Set incident power density and device area.
6. Configure temperature and dark-fit voltage range if needed.
7. Click **Analyze**.
8. Explore the extracted parameters, interactive plots, and comparison tables.
9. Download the results as a CSV file.

## Technologies

- HTML5
- CSS3
- JavaScript
- [Plotly.js](https://plotly.com/javascript/) – Interactive data visualization
- [Satoshi Font](https://www.fontshare.com/) – Interface typography

## Notes

- The application runs locally in your browser.
- No Python installation or backend server is required.
- Plotly.js and the Satoshi font are loaded from external CDNs, so an internet connection is needed for those resources.
- Analysis accuracy depends on measurement quality, voltage resolution, and the selected fitting range.

## License

This project is licensed under the MIT License. See the LICENSE file for details.
