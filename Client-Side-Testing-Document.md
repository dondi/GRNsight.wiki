Test document [here](https://github.com/dondi/GRNsight/wiki/test---Client-Side-Testing-Document)

Legend:
* "Status" means whether that option is being used in the test procedure.




| GRNsight Option | Status |  Action | Result | 
| --------------- | ------ | ------- | ------ | 
|File Menu -> Print|DISABLED | Select | GRNsight should open the Print Dialogue Box, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select "To Unweighted SIF" | GRNsight should export an unweighted SIF file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select "To Weighted SIF" | GRNsight should export an weighted SIF file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select "To Unweighted GraphML" | GRNsight should export an unweighted GraphML file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Export Data|DISABLED | Select "To Weighted GraphML" | GRNsight should export an weighted GraphML file from the graph currently loaded, if there is a graph loaded|
|File Menu -> Reload|DISABLED | Select | The graph should center, zoom to 100%, and reapply the force graph parameters, if there is a graph loaded|
|Side Bar - Hide/Show Edge Weights|DISABLED | Select "Show With Mouse Over" |  A single edge weight should display when user mouses over a single edge.|
|Side Bar - Hide/Show Edge Weights|DISABLED | Select "Always Show Edge Weights" |  All edge weights should always be visible.|
|Side Bar - Hide/Show Edge Weights|DISABLED | Select "Never Show Edge Weights" |  No edge weights are visible.|
|Menu -> Format|ENABLED | Select "Show With Mouse Over" | The edge weight should display when user mouses over an edge.|
|Menu -> Format|ENABLED | Select "Always Show Edge Weights" | The edge weight should always be visible.|
|Menu -> Format|ENABLED | Select "Never Show Edge Weights" | The edge weight should not be displayed.|
|Viewport Size|ENABLED | Keep as Detected |  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.|
|Viewport Size|ENABLED | Select "Small" |  The viewport size shoulbe set to small|
|Viewport Size|ENABLED | Select "Medium" |  The viewport size shoulbe set to medium|
|Viewport Size|ENABLED | Select "Large" |  The viewport size shoulbe set to large|
|Viewport Size|ENABLED | Select "Fit to Window" |  The viewport size should be automatically set to the size of the window|
|Restrict Graph to Viewport|DISABLED | Check | The graph bounding box should always be contained within the viewport.|
|Restrict Graph to Viewport|DISABLED | Uncheck | The graph bounding box should be allowed to extend past the viewport|
|Undo Reset|DISABLED | Click | The Force Graph Parameter sliders should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
|Reset|DISABLED | Click | The Force Graph Parameter sliders should revert to the default values, if Lock Force Graph Parameters is unchecked.|
|Lock Force Graph Parameters|DISABLED | Check | The Force Graph Parameter sliders should be disabled.|
|Lock Force Graph Parameters|DISABLED | Uncheck | The Force Graph Parameter sliders should be enabled.|
|Force Graph Parameter Sliders|DISABLED | Keep at Default Values | The graph should configure according to its default values if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Increase Link Distance | The graph edges should visibly increase in length if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Increase Charge | The graph nodes should visibly increase attraction with each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Decrease Charge | The graph nodes should visibly decrease attraction with each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Increase Charge Distance | The graph nodes should visibly increase charge distance if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Decrease Charge Distance | The graph nodes should visibly decrease charge distance if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Increase Gravity | The graph response to gravity should visibly increase if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Force Graph Parameter Sliders|DISABLED | Decrease Gravity | The graph response to gravity should visibly decrease if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|Load Graph|ENABLED | None | GRNsight should have no graph in the viewport|
|Load Graph|ENABLED | File Menu -> Open | GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.|
|Load Graph|ENABLED | File Menu -> Import SIF | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|Load Graph|ENABLED | File Menu -> Import GraphML | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|Load Graph|ENABLED | Demo Menu -> Demo #1 | GRNsight should generate an unweighted network graph from Demo #1|
|Load Graph|ENABLED | Demo Menu -> Demo #2 | GRNsight should generate a weighted network graph from Demo #2|
|Load Graph|ENABLED | Demo Menu -> Demo #3 | GRNsight should generate an unweighted network graph from Demo #3|
|Load Graph|ENABLED | Demo Menu -> Demo #4 | GRNsight should generate a weighted network graph from Demo #4|
|D-Pad Control|DISABLED | Click Right Arrow | The graph should shift to the left if there is a graph loaded|
|D-Pad Control|DISABLED | Click Left Arrow | The graph should shift to the right if there is a graph loaded|
|D-Pad Control|DISABLED | Click Up Arrow | The graph should shift down if there is a graph loaded|
|D-Pad Control|DISABLED | Click Down Arrow | The graph should shift up if there is a graph loaded|
|D-Pad Control|DISABLED | Click Center Button | The graph should move to the center if there is a graph loaded|
|Zoom Slider|DISABLED | Increase Zoom Level | The graph should zoom in if there is a graph loaded|
|Zoom Slider|DISABLED | Decrease Zoom Level | The graph should zoom out if there is a graph loaded|
|Edit Menu -> Preferences|DISABLED | Select "Format edges based on optimized weight parameters" | GRNsight should format edges based on optimized weight parameters when a graph is loaded|
|Edit Menu -> Preferences|DISABLED | Select "Default to black edges with regular arrowheads" | GRNsight should default to black edges with regular arrowheads when a graph is loaded|

## Test 1
Instructions:
- Load Graph - None
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should display when user mouses over an edge.

## Test 2
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should display when user mouses over an edge.

## Test 3
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should display when user mouses over an edge.

## Test 4
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should display when user mouses over an edge.

## Test 5
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should display when user mouses over an edge.

## Test 6
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should display when user mouses over an edge.

## Test 7
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should display when user mouses over an edge.

## Test 8
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should display when user mouses over an edge.

## Test 9
Instructions:
- Load Graph - None
- Viewport Size - Select "Small"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to small
- The edge weight should display when user mouses over an edge.

## Test 10
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Small"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The edge weight should display when user mouses over an edge.

## Test 11
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Small"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The edge weight should display when user mouses over an edge.

## Test 12
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Small"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The edge weight should display when user mouses over an edge.

## Test 13
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Small"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to small
- The edge weight should display when user mouses over an edge.

## Test 14
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Small"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to small
- The edge weight should display when user mouses over an edge.

## Test 15
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Small"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to small
- The edge weight should display when user mouses over an edge.

## Test 16
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Small"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to small
- The edge weight should display when user mouses over an edge.

## Test 17
Instructions:
- Load Graph - None
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to medium
- The edge weight should display when user mouses over an edge.

## Test 18
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The edge weight should display when user mouses over an edge.

## Test 19
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The edge weight should display when user mouses over an edge.

## Test 20
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The edge weight should display when user mouses over an edge.

## Test 21
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to medium
- The edge weight should display when user mouses over an edge.

## Test 22
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to medium
- The edge weight should display when user mouses over an edge.

## Test 23
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to medium
- The edge weight should display when user mouses over an edge.

## Test 24
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to medium
- The edge weight should display when user mouses over an edge.

## Test 25
Instructions:
- Load Graph - None
- Viewport Size - Select "Large"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to large
- The edge weight should display when user mouses over an edge.

## Test 26
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Large"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The edge weight should display when user mouses over an edge.

## Test 27
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Large"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The edge weight should display when user mouses over an edge.

## Test 28
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Large"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The edge weight should display when user mouses over an edge.

## Test 29
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Large"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to large
- The edge weight should display when user mouses over an edge.

## Test 30
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Large"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to large
- The edge weight should display when user mouses over an edge.

## Test 31
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Large"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to large
- The edge weight should display when user mouses over an edge.

## Test 32
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Large"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to large
- The edge weight should display when user mouses over an edge.

## Test 33
Instructions:
- Load Graph - None
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size should be automatically set to the size of the window
- The edge weight should display when user mouses over an edge.

## Test 34
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The edge weight should display when user mouses over an edge.

## Test 35
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The edge weight should display when user mouses over an edge.

## Test 36
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The edge weight should display when user mouses over an edge.

## Test 37
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size should be automatically set to the size of the window
- The edge weight should display when user mouses over an edge.

## Test 38
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size should be automatically set to the size of the window
- The edge weight should display when user mouses over an edge.

## Test 39
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size should be automatically set to the size of the window
- The edge weight should display when user mouses over an edge.

## Test 40
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size should be automatically set to the size of the window
- The edge weight should display when user mouses over an edge.

## Test 41
Instructions:
- Load Graph - None
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should always be visible.

## Test 42
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should always be visible.

## Test 43
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should always be visible.

## Test 44
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should always be visible.

## Test 45
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should always be visible.

## Test 46
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should always be visible.

## Test 47
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should always be visible.

## Test 48
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should always be visible.

## Test 49
Instructions:
- Load Graph - None
- Viewport Size - Select "Small"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to small
- The edge weight should always be visible.

## Test 50
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Small"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The edge weight should always be visible.

## Test 51
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Small"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The edge weight should always be visible.

## Test 52
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Small"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The edge weight should always be visible.

## Test 53
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Small"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to small
- The edge weight should always be visible.

## Test 54
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Small"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to small
- The edge weight should always be visible.

## Test 55
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Small"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to small
- The edge weight should always be visible.

## Test 56
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Small"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to small
- The edge weight should always be visible.

## Test 57
Instructions:
- Load Graph - None
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to medium
- The edge weight should always be visible.

## Test 58
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The edge weight should always be visible.

## Test 59
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The edge weight should always be visible.

## Test 60
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The edge weight should always be visible.

## Test 61
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to medium
- The edge weight should always be visible.

## Test 62
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to medium
- The edge weight should always be visible.

## Test 63
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to medium
- The edge weight should always be visible.

## Test 64
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to medium
- The edge weight should always be visible.

## Test 65
Instructions:
- Load Graph - None
- Viewport Size - Select "Large"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to large
- The edge weight should always be visible.

## Test 66
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Large"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The edge weight should always be visible.

## Test 67
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Large"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The edge weight should always be visible.

## Test 68
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Large"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The edge weight should always be visible.

## Test 69
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Large"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to large
- The edge weight should always be visible.

## Test 70
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Large"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to large
- The edge weight should always be visible.

## Test 71
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Large"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to large
- The edge weight should always be visible.

## Test 72
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Large"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to large
- The edge weight should always be visible.

## Test 73
Instructions:
- Load Graph - None
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size should be automatically set to the size of the window
- The edge weight should always be visible.

## Test 74
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The edge weight should always be visible.

## Test 75
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The edge weight should always be visible.

## Test 76
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The edge weight should always be visible.

## Test 77
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size should be automatically set to the size of the window
- The edge weight should always be visible.

## Test 78
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size should be automatically set to the size of the window
- The edge weight should always be visible.

## Test 79
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size should be automatically set to the size of the window
- The edge weight should always be visible.

## Test 80
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size should be automatically set to the size of the window
- The edge weight should always be visible.

## Test 81
Instructions:
- Load Graph - None
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should not be displayed.

## Test 82
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should not be displayed.

## Test 83
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should not be displayed.

## Test 84
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should not be displayed.

## Test 85
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should not be displayed.

## Test 86
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should not be displayed.

## Test 87
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should not be displayed.

## Test 88
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Keep as Detected
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The edge weight should not be displayed.

## Test 89
Instructions:
- Load Graph - None
- Viewport Size - Select "Small"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to small
- The edge weight should not be displayed.

## Test 90
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Small"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The edge weight should not be displayed.

## Test 91
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Small"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The edge weight should not be displayed.

## Test 92
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Small"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The edge weight should not be displayed.

## Test 93
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Small"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to small
- The edge weight should not be displayed.

## Test 94
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Small"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to small
- The edge weight should not be displayed.

## Test 95
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Small"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to small
- The edge weight should not be displayed.

## Test 96
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Small"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to small
- The edge weight should not be displayed.

## Test 97
Instructions:
- Load Graph - None
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to medium
- The edge weight should not be displayed.

## Test 98
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The edge weight should not be displayed.

## Test 99
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The edge weight should not be displayed.

## Test 100
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The edge weight should not be displayed.

## Test 101
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to medium
- The edge weight should not be displayed.

## Test 102
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to medium
- The edge weight should not be displayed.

## Test 103
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to medium
- The edge weight should not be displayed.

## Test 104
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Medium"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to medium
- The edge weight should not be displayed.

## Test 105
Instructions:
- Load Graph - None
- Viewport Size - Select "Large"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to large
- The edge weight should not be displayed.

## Test 106
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Large"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The edge weight should not be displayed.

## Test 107
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Large"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The edge weight should not be displayed.

## Test 108
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Large"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The edge weight should not be displayed.

## Test 109
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Large"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to large
- The edge weight should not be displayed.

## Test 110
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Large"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to large
- The edge weight should not be displayed.

## Test 111
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Large"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to large
- The edge weight should not be displayed.

## Test 112
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Large"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to large
- The edge weight should not be displayed.

## Test 113
Instructions:
- Load Graph - None
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size should be automatically set to the size of the window
- The edge weight should not be displayed.

## Test 114
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The edge weight should not be displayed.

## Test 115
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The edge weight should not be displayed.

## Test 116
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The edge weight should not be displayed.

## Test 117
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size should be automatically set to the size of the window
- The edge weight should not be displayed.

## Test 118
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size should be automatically set to the size of the window
- The edge weight should not be displayed.

## Test 119
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size should be automatically set to the size of the window
- The edge weight should not be displayed.

## Test 120
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Fit to Window"
- Menu -> Format - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size should be automatically set to the size of the window
- The edge weight should not be displayed.





