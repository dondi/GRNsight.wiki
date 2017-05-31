

| GRNsight Option | Status |  Action | Result | 
| --------------- | ------ | ------- | ------ | 
|File Menu -> Print|DISABLED | Click | GRNsight should open the Print Dialogue Box, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select ``To Unweighted SIF'' | GRNsight should export an unweighted SIF file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select To Weighted SIF | GRNsight should export an weighted SIF file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select To Unweighted GraphML | GRNsight should export an unweighted GraphML file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select To Weighted GraphML | GRNsight should export an weighted GraphML file from the graph currently loaded, if there is a graph loaded|
|File -> Reload|DISABLED | Click | The graph should center, zoom to 100%, and reapply the force graph parameters, if there is a graph loaded|
|Side Bar -> Hide/Show Edge Weights|DISABLED | Show With Mouse Over | The edge weight should display when user mouses over an edge.|
|Side Bar -> Hide/Show Edge Weights|DISABLED | Always Show Edge Weights | The edge weight should always be visible.|
|Side Bar -> Hide/Show Edge Weights|DISABLED | Never Show Edge Weights | The edge weight should not be displayed.|
|Viewport Size|ENABLED | Detected | The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.|
|Viewport Size|ENABLED | Small | The viewport size should be set to small, unless this was the size automatically detected.|
|Viewport Size|ENABLED | Medium | The viewport size should be set to medium, unless this was the size automatically detected.|
|Viewport Size|ENABLED | Large | The viewport size should be set to large, unless this was the size automatically detected.|
|Restrict Graph to Viewport|DISABLED | Checked | The bounding box should always be within the viewport.|
|Restrict Graph to Viewport|DISABLED | Unchecked | The bounding box should be allowed to be past the viewport|
|Undo Reset|DISABLED | Click | The sliders should undo the effects of the reset, if the Undo Reset button is enabled.|
|Reset|DISABLED | Click | The sliders should revert to its original configuration, if Lock Force Graph Parameters is unchecked.|
|Lock Force Graph Parameters|DISABLED | Checked | The sliders should be disabled.|
|Lock Force Graph Parameters|DISABLED | Unchecked | The sliders should be enabled.|
|Sliders|DISABLED | Keep at Default Values | The graph should configure according to its default values if there is a graph loaded.|
|Sliders|DISABLED | Link Distance Increase | The graph edges should visibly decrease in length if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Sliders|DISABLED | Link Distance Decrease | The graph edges should visibly increase in length if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Sliders|DISABLED | Charge Increase | The graph nodes should visibly increase attraction with each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Sliders|DISABLED | Charge Decrease | The graph nodes should visibly decrease attraction with each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Sliders|DISABLED | Charge Distance Increase | The graph nodes should visibly increase charge distance if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Sliders|DISABLED | Charge Distance Decrease | The graph nodes should visibly decrease charge distance if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Sliders|DISABLED | Gravity Increase | The graph response to gravity should visibly increase if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Sliders|DISABLED | Gravity Decrease | The graph response to gravity should visibly decrease if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Load Graph|ENABLED | None | GRNsight should have no graph in the viewport|
|Load Graph|ENABLED | File Tab - Open Excel Workbook | GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.|
|Load Graph|ENABLED | File Tab - Import SIF | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|Load Graph|ENABLED | File Tab - Import GraphML | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|Load Graph|ENABLED | Demo - Demo #1 | GRNsight should generate an unweighted network graph from Demo #1|
|Load Graph|ENABLED | Demo - Demo #2 | GRNsight should generate a weighted network graph from Demo #2|
|Load Graph|ENABLED | Demo - Demo #3 | GRNsight should generate an unweighted network graph from Demo #3|
|Load Graph|ENABLED | Demo - Demo #4 | GRNsight should generate a weighted network graph from Demo #4|
|D-Pad Control|DISABLED | Click Right Arrow | The graph should shift to the left if there is a graph loaded|
|D-Pad Control|DISABLED | Click Left Arrow | The graph should shift to the right if there is a graph loaded|
|D-Pad Control|DISABLED | Click Up Arrow | The graph should shift down if there is a graph loaded|
|D-Pad Control|DISABLED | Click Down Arrow | The graph should shift up if there is a graph loaded|
|D-Pad Control|DISABLED | Click Center Button | The graph should move to the center if there is a graph loaded|
|Zoom Slider|DISABLED | Increase Zoom Level | The graph should zoom in if there is a graph loaded|
|Zoom Slider|DISABLED | Decrease Zoom Level | The graph should zoom out if there is a graph loaded|
|Edit - Preferences|DISABLED | Format edges based on optimized weight parameters | GRNsight should format edges based on optimized weight parameters when a graph is loaded|
|Edit - Preferences|DISABLED | Default to black edges with regular arrowheads | GRNsight should default to black edges with regular arrowheads when a graph is loaded|

## Test 1
Instructions:
- Load Graph - None
- Viewport Size - Detected

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.

## Test 2
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Detected

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.

## Test 3
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Detected

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.

## Test 4
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Detected

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.

## Test 5
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Detected

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.

## Test 6
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Detected

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.

## Test 7
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Detected

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.

## Test 8
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Detected

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.

## Test 9
Instructions:
- Load Graph - None
- Viewport Size - Small

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to small, unless this was the size automatically detected.

## Test 10
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Small

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.

## Test 11
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Small

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.

## Test 12
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Small

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.

## Test 13
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Small

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to small, unless this was the size automatically detected.

## Test 14
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Small

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to small, unless this was the size automatically detected.

## Test 15
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Small

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to small, unless this was the size automatically detected.

## Test 16
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Small

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to small, unless this was the size automatically detected.

## Test 17
Instructions:
- Load Graph - None
- Viewport Size - Medium

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to medium, unless this was the size automatically detected.

## Test 18
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Medium

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.

## Test 19
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Medium

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.

## Test 20
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Medium

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.

## Test 21
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Medium

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to medium, unless this was the size automatically detected.

## Test 22
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Medium

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to medium, unless this was the size automatically detected.

## Test 23
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Medium

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to medium, unless this was the size automatically detected.

## Test 24
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Medium

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to medium, unless this was the size automatically detected.

## Test 25
Instructions:
- Load Graph - None
- Viewport Size - Large

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to large, unless this was the size automatically detected.

## Test 26
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Large

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.

## Test 27
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Large

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.

## Test 28
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Large

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.

## Test 29
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Large

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to large, unless this was the size automatically detected.

## Test 30
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Large

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to large, unless this was the size automatically detected.

## Test 31
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Large

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to large, unless this was the size automatically detected.

## Test 32
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Large

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to large, unless this was the size automatically detected.

