

| GRNsight Option | Status |  Action | Result | 
| --------------- | ------ | ------- | ------ | 
|File Menu -> Print|DISABLED | Click | GRNsight should open the Print Dialogue Box, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select To Unweighted SIF | GRNsight should export an unweighted SIF file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select To Weighted SIF | GRNsight should export an weighted SIF file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select To Unweighted GraphML | GRNsight should export an unweighted GraphML file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select To Weighted GraphML | GRNsight should export an weighted GraphML file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Reload|DISABLED | Select | The graph should center, zoom to 100%, and reapply the force graph parameters, if there is a graph loaded|
|Side Bar -> Hide/Show Edge Weights|ENABLED | Select "Show With Mouse Over" | A single edge weight should display when user mouses over a single edge.|
|Side Bar -> Hide/Show Edge Weights|ENABLED | Select "Always Show Edge Weights" | All edge weights should always be visible.|
|Side Bar -> Hide/Show Edge Weights|ENABLED | Select "Never Show Edge Weights" | No edge weights are visible.|
|Viewport Size|ENABLED | Keep as detected | Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.|
|Viewport Size|ENABLED | Select "Small" | The viewport size should be set to small.|
|Viewport Size|ENABLED | Select "Medium" | The viewport size should be set to medium.|
|Viewport Size|ENABLED | Select "Large" | The viewport size should be set to large.|
|Restrict Graph to Viewport|DISABLED | Checked | The graph bounding box should always be contained within the viewport.|
|Restrict Graph to Viewport|DISABLED | Unchecked | The graph bounding box should be allowed to extend past the viewport|
|Undo Reset|DISABLED | Click | The Force Graph Parameter sliders should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
|Reset|DISABLED | Click | The Force Graph Parameter sliders should revert to the default values, if Lock Force Graph Parameters is unchecked.|
|Lock Force Graph Parameters|DISABLED | Checked | The Force Graph Parameter sliders should be disabled.|
|Lock Force Graph Parameters|DISABLED | Unchecked | The Force Graph Parameter sliders should be enabled.|
|Force Graph Parameter Sliders|DISABLED | Keep at Default Values | The graph should be laid out according to the default values of the force graph parameter sliders, if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Link Distance Increase | The graph edges should visibly increase in length if Lock Force Graph Parameters is unchecked and if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Link Distance Decrease | The graph edges should visibly decrease in length if Lock Force Graph Parameters is unchecked and if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Charge Increase | The graph nodes should visibly increase attraction to each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Charge Decrease | The graph nodes should visibly decrease attraction to each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Charge Distance Increase | The graph nodes should visibly decrease attraction to each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Charge Distance Decrease | The graph nodes should visibly increase attraction to each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Gravity Increase | The nodes should more tightly cluster together towards the center of the graph if Lock Force Graph Parameters is unchecked and if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Gravity Decrease | The nodes should expand away from the center of the graph visibly decrease if Lock Force Graph Parameters is unchecked and if there is a graph loaded.|
|Load Graph|ENABLED | None | GRNsight should have no graph in the viewport|
|Load Graph|ENABLED | File Tab - Open Excel Workbook | GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.|
|Load Graph|ENABLED | File Tab - Import SIF | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|Load Graph|ENABLED | File Tab - Import GraphML | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|Load Graph|ENABLED | Demo Menu -> Demo #1 | GRNsight should generate an unweighted network graph from Demo #1|
|Load Graph|ENABLED | Demo Menu -> Demo #2 | GRNsight should generate a weighted network graph from Demo #2|
|Load Graph|ENABLED | Demo Menu -> Demo #3 | GRNsight should generate an unweighted network graph from Demo #3|
|Load Graph|ENABLED | Demo Menu -> Demo #4 | GRNsight should generate a weighted network graph from Demo #4|
|D-Pad Control|DISABLED | Click Right Arrow | The graph should shift to the left if there is a graph loaded|
|D-Pad Control|DISABLED | Click Left Arrow | The graph should shift to the right if there is a graph loaded|
|D-Pad Control|DISABLED | Click Up Arrow | The graph should shift down if there is a graph loaded|
|D-Pad Control|DISABLED | Click Down Arrow | The graph should shift up if there is a graph loaded|
|D-Pad Control|DISABLED | Click Center Button | The graph should move to the center of the bounding box (note that it is not the same thing as the viewport, if there is a graph loaded|
|Zoom Slider|DISABLED | Increase Zoom Level | The graph should zoom in (get larger) if there is a graph loaded|
|Zoom Slider|DISABLED | Decrease Zoom Level | The graph should zoom out (get smaller) if there is a graph loaded|
|Edit - Preferences|DISABLED | Format edges based on optimized weight parameters | GRNsight should format edges based on optimized weight parameters when a weighted graph is loaded|
|Edit - Preferences|DISABLED | Default to black edges with regular arrowheads | GRNsight should default to black edges with regular arrowheads when a weighted graph is loaded|

## Test 1
Instructions:
- Load Graph - None
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should display when user mouses over an edge.

## Test 2
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should display when user mouses over an edge.

## Test 3
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should display when user mouses over an edge.

## Test 4
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should display when user mouses over an edge.

## Test 5
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should display when user mouses over an edge.

## Test 6
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should display when user mouses over an edge.

## Test 7
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should display when user mouses over an edge.

## Test 8
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should display when user mouses over an edge.

## Test 9
Instructions:
- Load Graph - None
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 10
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 11
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 12
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 13
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 14
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 15
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 16
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 17
Instructions:
- Load Graph - None
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 18
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 19
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 20
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 21
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 22
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 23
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 24
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 25
Instructions:
- Load Graph - None
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 26
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 27
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 28
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 29
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 30
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 31
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 32
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Show With Mouse Over

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should display when user mouses over an edge.

## Test 33
Instructions:
- Load Graph - None
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should always be visible.

## Test 34
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should always be visible.

## Test 35
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should always be visible.

## Test 36
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should always be visible.

## Test 37
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should always be visible.

## Test 38
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should always be visible.

## Test 39
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should always be visible.

## Test 40
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should always be visible.

## Test 41
Instructions:
- Load Graph - None
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 42
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 43
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 44
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 45
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 46
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 47
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 48
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 49
Instructions:
- Load Graph - None
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 50
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 51
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 52
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 53
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 54
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 55
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 56
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 57
Instructions:
- Load Graph - None
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 58
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 59
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 60
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 61
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 62
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 63
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 64
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Always Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should always be visible.

## Test 65
Instructions:
- Load Graph - None
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should not be displayed.

## Test 66
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should not be displayed.

## Test 67
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should not be displayed.

## Test 68
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should not be displayed.

## Test 69
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should not be displayed.

## Test 70
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should not be displayed.

## Test 71
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should not be displayed.

## Test 72
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Detected
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.
- The edge weight should not be displayed.

## Test 73
Instructions:
- Load Graph - None
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 74
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 75
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 76
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 77
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 78
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 79
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 80
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Small
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to small, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 81
Instructions:
- Load Graph - None
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 82
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 83
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 84
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 85
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 86
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 87
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 88
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Medium
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to medium, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 89
Instructions:
- Load Graph - None
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should have no graph in the viewport
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 90
Instructions:
- Load Graph - File Tab - Open Excel Workbook
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 91
Instructions:
- Load Graph - File Tab - Import SIF
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 92
Instructions:
- Load Graph - File Tab - Import GraphML
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 93
Instructions:
- Load Graph - Demo - Demo #1
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #1
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 94
Instructions:
- Load Graph - Demo - Demo #2
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #2
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 95
Instructions:
- Load Graph - Demo - Demo #3
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate an unweighted network graph from Demo #3
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should not be displayed.

## Test 96
Instructions:
- Load Graph - Demo - Demo #4
- Viewport Size - Large
- Side Bar -> Hide/Show Edge Weights - Never Show Edge Weights

Results:
- GRNsight should generate a weighted network graph from Demo #4
- The viewport size should be set to large, unless this was the size automatically detected.
- The edge weight should not be displayed.

