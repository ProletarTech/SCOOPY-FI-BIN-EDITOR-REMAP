# Scoopy FI BIN Editor Remap

A standalone, browser-based editor for supported Scoopy FI BIN files. It requires no server, build step, or additional dependencies.

## Open the editor

- **GitHub Pages:** open the repository's Pages URL and select **Open the editor** on the home page.
- **Local use:** open [Editor bin K25G-611.html](./Editor%20bin%20K25G-611.html) in a modern browser.

If Pages is not enabled yet, a repository administrator can enable it under **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.

## Google search visibility

The site includes a descriptive home page, page titles and descriptions, canonical URLs, crawler access rules, and a sitemap. These help search engines understand and discover the project, but do not guarantee ranking or immediate indexing.

After GitHub Pages is publicly available:

1. In the repository's **About** section, use a clear description such as: *Browser-based Scoopy FI 2015 K25G-611 ECU BIN editor for ignition, fuel, TPS axis, and limiter maps.*
2. Add relevant repository topics, for example: `scoopy-fi`, `ecu-remap`, `bin-editor`, `motorcycle`, and `github-pages`.
3. Add the Pages URL as a property in [Google Search Console](https://search.google.com/search-console/). For HTML-file verification, upload the provided `google94a6c831103da616.html` to the published site root without renaming it, then use **Verify**. The expected verification URL is `https://proletartech.github.io/SCOOPY-FI-BIN-EDITOR-REMAP/google94a6c831103da616.html`. Keep the file in the repository so Google can recheck ownership.
4. Submit the sitemap: `https://proletartech.github.io/SCOOPY-FI-BIN-EDITOR-REMAP/sitemap.xml`.
5. Use **URL Inspection** in Search Console to request indexing of the home page and editor page.

Google decides when and whether to index pages. Public deployment and Search Console submission are prerequisites; indexing may take time.

## Load a BIN file

1. Select **Open .bin file** and choose the BIN you want to edit.
2. The editor accepts files that are exactly **262,144 bytes (256 KB)**.
3. Check the load message. The expected identifier is `SV850T06C121RV101` at address `0x6730`. A different identifier produces a warning; it does not prove that the file is compatible.
4. Optionally select **Compare with stock file** and choose a compatible stock BIN. Orange cells then indicate values that differ from the comparison file. Without a comparison file, differences are shown against the originally loaded BIN.

The editor uses fixed table offsets for this ECU layout. Do not edit or export a file unless you have confirmed that its layout is compatible.

## Read the maps

The map grid contains **29 RPM rows × 25 TPS columns**:

- **Ignition 1:** 8-bit values displayed as degrees before TDC.
- **Fuel 1** and **Fuel 2:** 16-bit values displayed in microseconds (µs).
- The other tabs show the **TPS axis** and **Limiter** values.

The heatmap runs from blue (low) through cyan, green, and yellow to red (high). Orange highlighting indicates a difference from the comparison baseline.

## Select cells

- Click a cell to select it. Drag across cells to select a rectangular range.
- **Ctrl+click** (or **Command+click** on macOS) adds or removes individual cells from a non-contiguous selection.
- **Shift+click** selects a range from the anchor cell. **Shift+drag** extends that range.
- Click a TPS column heading to select the column, or an RPM row heading to select the row.
- Use **Shift+Arrow keys** to extend a range with the keyboard. Use the arrow keys to move the active cell.
- Press **Esc** to clear the selection. Esc also cancels an edit or preview, closes the 3D dialog, or exits full-map view, depending on the current context.

The selection summary shows the selected-cell count and the minimum, maximum, and average values.

## Edit values

### Edit one map cell

1. Select a cell.
2. Type a number, or press **Enter** or **F2** to open its inline editor.
3. Press **Enter** or click outside the cell to apply the value. Press **Esc** to cancel.

Ignition values are quantized to the map's 8-bit resolution. Fuel values are stored as 16-bit integers.

### Edit multiple cells

Select one or more cells, enter a value in the operation field, and choose an operation:

- **Set:** replace selected values.
- **+ Add / − Subtract:** add or subtract the entered amount.
- **+ Percent / − Percent:** increase or decrease by the entered percentage. For example, enter `5` to change values by 5%.
- **Smooth:** average each selected cell with its surrounding cells.

Bulk operations open a change preview. Select **Apply changes** to commit or press **Esc** to cancel.

### Copy and paste

- Press **Ctrl+C** (or **Command+C** on macOS) to copy the selection as tab-separated values.
- Press **Ctrl+V** (or **Command+V**) to paste tab-separated values into the map. A preview appears before changes are applied.
- Non-contiguous selections are copied as a bounding grid; unselected gaps are blank, and blank cells are skipped when pasting.

Clipboard access depends on browser permissions. If copying is unavailable, the editor reports the failure.

## TPS axis and limiter

- **TPS Axis** displays 25 axis values. Change a value and commit the field to review the proposed change.
- **Limiter** displays the supported RPM values by address. When comparing stock files, paired values are expected to differ by 100 RPM; preserve that difference to avoid zero hysteresis.

Both sections preview edits before applying them.

## Undo, lock, and full-map view

- **Undo / Redo** and **Ctrl+Z / Ctrl+Y** reverse or restore recent edits.
- **Lock map** disables editing controls until the map is unlocked.
- **Full map view** hides surrounding controls to enlarge the grid. Press **Esc** or choose **Show toolbar** to return.

## 3D surface view

Choose **3D visualization** to view Ignition 1, Fuel 1, or Fuel 2 as a surface. Select a color scheme, then:

- Drag on the graph to rotate it.
- Use the mouse wheel or the zoom slider to zoom.
- Adjust elevation and rotation with their sliders.
- Choose **Reset view** to restore the initial angles and zoom.
- Choose **Save screenshot** to download a PNG.

The graph axes are TPS, RPM, and the map value.

## Save the edited file

1. Set **Output file name** if desired.
2. Select **Download .bin file** and confirm the download.
3. The editor downloads a new BIN; it does not overwrite the original file.
4. Validate the output and verify its checksum with suitable tools before use. The checksum indicator displays stored bytes at `0x1B648`; it is not a checksum recalculation or compatibility guarantee.

The editor automatically saves a working session in the browser's local storage. **Restore session** can recover it in the same browser profile. This session is not uploaded or shared between browsers.

## Data handling and safety

BIN contents are processed locally in your browser and are not uploaded by the application. This public repository ignores `*.bin` files. Keep stock and modified firmware files out of the repository, and do not publish files you are not authorized to share.
