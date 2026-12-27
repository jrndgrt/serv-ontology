# SERV ontology and Excel panel (prototype)

An ontology of measurements in animal trials (variables, units with conversions, levels, Dutch and English labels, validity rules) and a side panel for Excel that reads it. Prototype with made-up starter content.

| File | What it is |
|---|---|
| `INSTALL.md` | how to install, use and update the panel |
| `ontologies/` | the published versions of the ontology and their list; the panel reads them from here |
| `serv_ontology.ttl` | the newest published ontology, 0.4.0 (Turtle) |
| `serv_shapes.ttl` | the validity rules (SHACL) |
| `taskpane.html` | the Excel panel, one page with the ontology and the Turtle reader N3.js (MIT, `N3_LICENSE.md`) inside |
| `manifest.xml` | the file Excel needs to show the panel |
| `assets/` | the icon of the button on the Excel ribbon: the logo of LANUPRO (Ghent University), which belongs to the lab |
| `index.html` | the same panel on a practice sheet, to try without Excel |

These files are generated. The source and the build script are kept elsewhere; do not edit here.

No licence has been chosen yet for this repository.
