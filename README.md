# VCV modules crediting Claude

A searchable index of VCV Rack modules whose public Git repositories credit Claude: 485 modules from 67 plugins, checked on 15 December 2026.

A credit can mean anything from one docs fix to the whole module. Each entry shows what was credited and links to the commits. Developers choose whether to leave credits, so a missing module may still have used AI.

## Files

- `index.html`: the site, with no build step
- `data.json`: the data it loads, one plugin per line
- `modules.csv`: the same list as a spreadsheet

To run it locally, use `python3 -m http.server` in this folder and open http://localhost:8000.

## Corrections

Open an issue with the module name and a link to the commit or file that shows the problem.

Plugin and module details come from the [VCV Library](https://github.com/VCVRack/library). This project isn't affiliated with VCV or Anthropic.
