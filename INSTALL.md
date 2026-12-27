# Installing and updating the Excel panel "SERV columns"

The panel is a web page. Excel only needs a small file, `manifest.xml`, that tells it where the page is. Nothing else is installed on the PC.

## A. Desktop Excel on Windows (once per PC)

1. Put `manifest.xml` in a folder that holds nothing else, and share that folder (right-click the folder, Properties, Sharing). Note its network path, of the form `\\pc-name\folder-name`.
   One shared folder can serve all PCs, as long as they can all open it.
2. Open Excel. Choose **File > Options > Trust Center > Trust Center Settings > Trusted Add-in Catalogs**.
3. Type the network path in **Catalog Url** and press **Add catalog**. A path that starts with `C:\` is not accepted.
4. Tick **Show in Menu** on the new line, press **OK**, and close and reopen Excel.
5. Choose **Home > Add-ins > Advanced**. ("More Add-ins" only opens the public store.)
6. Open the tab **Shared Folder**, choose **SERV columns** and press **Add**.
7. A button **SERV columns**, with the blue LANUPRO logo, appears at the right end of the **Home** tab. Click it to open the panel.

The button is there in every workbook. It should still be there after Excel is closed and opened again, as long as the PC can reach the shared folder; Microsoft's instructions do not promise this in so many words, so check it once on each PC. If the button is gone, repeat steps 5 and 6.

A workbook in which the panel was used opens the panel by itself the next time, on a PC where the panel is installed. Untick **Open this panel by itself with this workbook** at the bottom of the panel to stop that for a workbook.

### Getting the button on a PC that already had the panel (once)

The button came with panel version 0.3.0 and needs the new `manifest.xml`.

1. Replace `manifest.xml` in the shared folder with the new file. Keep the folder free of other files.
2. Close all Excel windows and open Excel again.
3. Choose **Home > Add-ins > Advanced**, open the tab **Shared Folder**, press **Refresh**, choose **SERV columns** and press **Add**.
4. Look for the button at the right end of the **Home** tab.

If the button does not appear, Excel is still using its stored copy of the old file. In Excel, choose **File > Options > Trust Center > Trust Center Settings > Trusted Add-in Catalogs**, tick **Next time Office starts, clear all previously-started web add-ins cache**, press OK, restart Excel and repeat step 3. If that box is not there: close Excel, delete everything inside the folder `%LOCALAPPDATA%\Microsoft\Office\16.0\Wef\` (paste that path in the address bar of File Explorer), open Excel and repeat step 3. This only removes Excel's stored copies of add-ins; no workbook is touched.

## B. Excel in the browser (for a quick try, once per browser)

1. Save `manifest.xml` on the PC.
2. Open a workbook in Excel on office.com.
3. Choose **Home > Add-ins > More Settings > Upload My Add-in**, browse to `manifest.xml` and press **Upload**.

## Using it

1. In section 1 of the panel, choose the layout of the sheet and the event from which days are counted (see "Layout and time" below).
2. In section 2, tick the categories of variables you work with, for example performance indicators or Weende analysis. The list shows the variables of all ticked categories together. The ticks are remembered on the PC. Search looks in every category and marks the ones that are not ticked. A new category in the ontology appears here by itself.
3. Put the cursor in the column that should get a name. In the panel, choose what you measured, the unit you write down, the level and the day, and press the blue button.
   - A column without a name gets the name.
   - A column that already has a name is changed only after a question. If the unit changes and the column holds values, you choose between converting the values and keeping them as typed. Nothing is ever changed without that question.
4. With **NL** chosen at the top, the column gets its Dutch name. Dutch and English names lead to the same term, so checking and converting work on both.
5. **Check values** marks doubtful values in red. **Convert to standard units** writes a second sheet with the standard English names and units; the sheet you typed in is not changed.

## Layout and time

A sheet is either wide or long. You choose this first.

| | Wide | Long |
|---|---|---|
| Rows | one row per animal or pen | one row per animal or pen and per moment |
| Where the day is | in the column name: `body_weight d0 [kg]`, `body_weight d21 [kg]` | in its own column: `trial_day` (Dutch `proefdag`), or `date`, or `timestamp` |
| Column names | one column per moment | one column per variable, without a day: `body_weight [kg]` |

- **Days count from.** A trial day always counts from a named event: the start of the experiment, the start of the round, placement or a change of diet for a pen, weaning for a group, or birth, farrowing or insemination for an animal. The panel asks for the event before it writes a name with a day or a column for the day. The choice is kept with the sheet.
- **Date of the event.** Optional. With it, the panel calculates the date from the day and the day from the date. If the date differs per row, for example the birth date of each animal, add the column `event_date` (Dutch `datum_gebeurtenis`) instead.
- **Time columns** (long layout): `trial_day`, `trial_day_to` (the last day, for a value over a period), `date`, `timestamp` and `event_date`. Add them with **Add a time column at the cursor**. Dates may be typed as Excel dates, as 26/01/2026 or as 2026-01-26.
- **The standard sheet is always long**: one row per unit and moment, with the columns `event`, `event_date`, `trial_day`, `trial_day_to`, `date` and then the variables in standard units. A wide sheet and a long sheet with the same data give the same standard sheet.
- **Changing the layout of a sheet that already has columns.** The panel does not rearrange a sheet. A sheet with days in its column names stays wide, and a sheet with a day or date column stays long; the panel says so and changes nothing, so nothing can be lost. To go on in the long layout from a wide sheet, make the standard sheet and continue there.
- One sheet has one event. Values counted from different events go on different sheets.

The panel keeps a record in a hidden sheet `_serv_columns`: every name it wrote, with the term, unit, level, ontology version, date and what was done.

## Ontology versions

The list under **Ontology** shows the published versions, the newest marked. The panel loads the newest when it opens. Choose an older one to go back, or press **Load newest**. If you want to try your own ontology, upload your `.ttl` file below the list.

## How updates arrive

| What changes | What you do |
|---|---|
| The panel itself, or a new ontology version | Nothing. They are on the web page, and every PC gets them when the panel is opened again. The panel version is shown at the bottom of the panel, the ontology version at the top. |
| The panel still shows the old version after an update | Close all Excel windows and open Excel again. Excel sometimes keeps a copy of the page for a while. |
| `manifest.xml` (rare: only when the address, the name or the button of the panel changes) | Replace the file in the shared folder, restart Excel and add the panel again as in steps 5 and 6. Each PC has to do this once. See "Getting the button on a PC that already had the panel" above. |
