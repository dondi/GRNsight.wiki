For each pull request, the following checklist will be filled out before merging the pull request. Anything not passing will be noted as a bug to be fixed before the pull request is merged.

**Pull Request Checklist: Classic and React**
_Note: please make sure to check the side panels and top menu items when you test these._
- [ ] Examine code comments adjacent to revised code and modify/delete as needed
- [ ] GitHub Actions C.I. build passes
- [ ] All five Demos look as expected when loaded
- [ ] Load an Excel file (GRN and PPI)
- [ ] Load a SIF file (GRN and PPI)
- [ ] Loading file with Error brings up error modal, and it looks as expected
- [ ] Loading file with Warning brings up warnings modal
- [ ] Loading a network from the database looks as expected when loaded (GRN and PPI)
- [ ] Restrict graph to viewport works as expected (check/uncheck)
- [ ] Viewport Size Changing works as expected (small/medium/large/fit)
- [ ] Force Graph Parameter Sliders change the number above them and have an effect on the graph
- [ ] D-pad left/right/top/bottom/center works as expected
- [ ] Zoom slider changes number and has effect on graph (viewport and menu)

**Pull Request Checklist: Classic-only**
_Note: please make sure to check the side panels and top menu items when you test these._
- [ ] Reload works as expected
- [ ] Load a GraphML file (GRN)
- [ ] Network can be exported to SIF (GRN and PPI) 
- [ ] Network can be exported to GraphML (GRN-only)
- [ ] Network, Expression data, and Additional Sheets can be exported to Excel
- [ ] Image can be exported to PNG, SVG and PDF
- [ ] Print works as expected
- [ ] Toggle between Grid Layout and Force Graph Layout works as expected
- [ ] Locking/Unlocking/Resetting/Undo Resetting the force graph parameters works as expected
- [ ] Enabling and disabling node coloring works as expected
- [ ] Node coloring options work as expected (selection top/bottom dataset, averaging values, changing max value)
- [ ] Weighted graph loaded with the "Enable Edge Coloring" option checked appears as expected
- [ ] Hide/Show Weights works as expected (always/never/upon mouseover)
- [ ] Edge Weight Normalization Factor can be changed (set/reset)
- [ ] Gray Edge Threshold can be changed, slider changes the number and has an effect on the graph
- [ ] Checking Show Gray Edges as Dashed works as expected (check/uncheck)
- [ ] Right click on a node opens gene page, page is populated with correct data (currently being fixed, though)

To copy it into the pull request, copy this:
````
**Pull Request Checklist: Classic and React**
_Note: please make sure to check the side panels and top menu items when you test these._
- [ ] Examine code comments adjacent to revised code and modify/delete as needed
- [ ] GitHub Actions C.I. build passes
- [ ] All five Demos look as expected when loaded
- [ ] Load an Excel file (GRN and PPI)
- [ ] Load a SIF file (GRN and PPI)
- [ ] Loading file with Error brings up error modal, and it looks as expected
- [ ] Loading file with Warning brings up warnings modal
- [ ] Loading a network from the database looks as expected when loaded (GRN and PPI)
- [ ] Restrict graph to viewport works as expected (check/uncheck)
- [ ] Viewport Size Changing works as expected (small/medium/large/fit)
- [ ] Force Graph Parameter Sliders change the number above them and have an effect on the graph
- [ ] D-pad left/right/top/bottom/center works as expected
- [ ] Zoom slider changes number and has effect on graph (viewport and menu)

**Pull Request Checklist: Classic-only**
_Note: please make sure to check the side panels and top menu items when you test these._
- [ ] Reload works as expected
- [ ] Load a GraphML file (GRN)
- [ ] Network can be exported to SIF (GRN and PPI) 
- [ ] Network can be exported to GraphML (GRN-only)
- [ ] Network, Expression data, and Additional Sheets can be exported to Excel
- [ ] Image can be exported to PNG, SVG and PDF
- [ ] Print works as expected
- [ ] Toggle between Grid Layout and Force Graph Layout works as expected
- [ ] Locking/Unlocking/Resetting/Undo Resetting the force graph parameters works as expected
- [ ] Enabling and disabling node coloring works as expected
- [ ] Node coloring options work as expected (selection top/bottom dataset, averaging values, changing max value)
- [ ] Weighted graph loaded with the "Enable Edge Coloring" option checked appears as expected
- [ ] Hide/Show Weights works as expected (always/never/upon mouseover)
- [ ] Edge Weight Normalization Factor can be changed (set/reset)
- [ ] Gray Edge Threshold can be changed, slider changes the number and has an effect on the graph
- [ ] Checking Show Gray Edges as Dashed works as expected (check/uncheck)
- [ ] Right click on a node opens gene page, page is populated with correct data (currently being fixed, though)

````