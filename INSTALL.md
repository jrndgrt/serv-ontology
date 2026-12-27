# Installing and updating the Excel panel "SERV columns"

The panel is a web page. Excel only needs a small file, `manifest.xml`, that tells it where the page is. Nothing else is installed on the PC.

## A. Desktop Excel on Windows (once per PC)

1. Put `manifest.xml` in a folder that holds nothing else, and share that folder (right-click the folder, Properties, Sharing). Note its network path, of the form `\\pc-name\folder-name`.
   One shared folder can serve all PCs, as long as they can all open it.
2. Open Excel. Choose **File > Options > Trust Center > Trust Center Settings > Trusted Add-in Catalogs**.
3. Type the network path in **Catalog Url** and press **Add catalog**. A path that starts with `C:\` is not accepted.
4. Tick **Show in Menu** on the new line, press **OK**, and close and reopen Excel.
5. Choose **Home > Add-ins > Advanced**. ("More Add-ins" only opens the public store.)
6. Open the tab **Shared Folder**, choose **SERV columns** and press **Add**. The panel opens at the right.

To open it again later: **Home > Add-ins**, where it is now listed.

## B. Excel in the browser (for a quick try, once per browser)

1. Save `manifest.xml` on the PC.
2. Open a workbook in Excel on office.com.
3. Choose **Home > Add-ins > More Settings > Upload My Add-in**, browse to `manifest.xml` and press **Upload**.

## Using it

1. Put the cursor in the column that should get a name.
2. In the panel, choose what you measured, the unit you write down, the level and the day, and press the blue button.
   - A column without a name gets the name.
   - A column that already has a name is changed only after a question. If the unit changes and the column holds values, you choose between converting the values and keeping them as typed. Nothing is ever changed without that question.
3. With **NL** chosen at the top, the column gets its Dutch name. Dutch and English names lead to the same term, so checking and converting work on both.
4. **Check values** marks doubtful values in red. **Convert to standard units** writes a second sheet with the standard English names and units; the sheet you typed in is not changed.

The panel keeps a record in a hidden sheet `_serv_columns`: every name it wrote, with the term, unit, level, ontology version, date and what was done.

## Ontology versions

The list under **Ontology** shows the published versions, the newest marked. The panel loads the newest when it opens. Choose an older one to go back, or press **Load newest**. A draft that is not published can be tried by choosing its `.ttl` file.

## How updates arrive

| What changes | What you do |
|---|---|
| The panel itself, or a new ontology version | Nothing. They are on the web page, and every PC gets them when the panel is opened again. The panel version is shown at the bottom of the panel, the ontology version at the top. |
| The panel still shows the old version after an update | Close all Excel windows and open Excel again. Excel sometimes keeps a copy of the page for a while. |
| `manifest.xml` (rare: only when the address or the name of the panel changes) | Replace the file in the shared folder and restart Excel. If the old panel stays, remove it under Home > Add-ins and add it again as in step 5 and 6. |
