Test document [here](https://github.com/dondi/GRNsight/wiki/test---Client-Side-Testing-Document)

Instructions [here](https://github.com/dondi/GRNsight/wiki/Updating-the-Automatic-Client-Side-Test-Generator)

Legend:
* "Status" means whether that option is being used in the test procedure.


| Included in Testing Protocol  | GRNsight Option |  User Action | Result | 
| --------------- | ------ | ------- | ------ | 
|NO | File Menu -> Print|Select | GRNsight should open the Print Dialogue Box, if there is a graph loaded|
|NO | File Menu -> Export Data|Select "To Unweighted SIF" | GRNsight should export an unweighted SIF file from the graph currently loaded, if there is a graph loaded|
|NO | File Menu -> Export Data|Select "To Weighted SIF" | GRNsight should export an weighted SIF file from the graph currently loaded, if there is a graph loaded|
|NO | File Menu -> Export Data|Select "To Unweighted GraphML" | GRNsight should export an unweighted GraphML file from the graph currently loaded, if there is a graph loaded|
|NO | File Menu -> Export Data|Select "To Weighted GraphML" | GRNsight should export an weighted GraphML file from the graph currently loaded, if there is a graph loaded|
|NO | File Menu -> Reload|Select | The graph should center, zoom to 100%, and reapply the force graph parameters, if there is a graph loaded|
|NO | Side Bar - Hide/Show Edge Weights|Select "Show With Mouse Over" |  A single edge weight should display when user mouses over a single edge.|
|NO | Side Bar - Hide/Show Edge Weights|Select "Always Show Edge Weights" |  All edge weights should always be visible.|
|NO | Side Bar - Hide/Show Edge Weights|Select "Never Show Edge Weights" |  No edge weights are visible.|
|YES | Format Menu|Select "Show With Mouse Over" | The edge weight should display when user mouses over an edge.|
|YES | Format Menu|Select "Always Show Edge Weights" | The edge weight should always be visible.|
|YES | Format Menu|Select "Never Show Edge Weights" | The edge weight should not be displayed.|
|YES | Format Menu|Check "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be disabled.|
|YES | Format Menu|Uncheck "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be enabled.|
|NO | Format Menu|Select "Reset Force Graph Parameters" |  |
|NO | Format Menu|Click "Undo Reset" | The Force Graph Parameter sliders should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
|YES | Viewport Size|Keep as Detected |  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.|
|YES | Viewport Size|Select "Small" |  The viewport size shoulbe set to small|
|YES | Viewport Size|Select "Medium" |  The viewport size shoulbe set to medium|
|YES | Viewport Size|Select "Large" |  The viewport size shoulbe set to large|
|YES | Viewport Size|Select "Fit to Window" |  The viewport size should be automatically set to the size of the window|
|NO | Restrict Graph to Viewport|Check | The graph bounding box should always be contained within the viewport.|
|NO | Restrict Graph to Viewport|Uncheck | The graph bounding box should be allowed to extend past the viewport|
|NO | Undo Reset Button|Click | The Force Graph Parameter sliders should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
|NO | Reset Force Graph Parameters Button|Click | The Force Graph Parameter sliders should revert to the default values, if Lock Force Graph Parameters is unchecked.|
|NO | Lock Force Graph Parameters CheckBox|Check | The Force Graph Parameter sliders should be disabled.|
|NO | Lock Force Graph Parameters CheckBox|Uncheck | The Force Graph Parameter sliders should be enabled.|
|NO | Force Graph Parameter Sliders|Keep at Default Values | The graph should configure according to its default values if there is a graph loaded.|
|NO | Force Graph Parameter Sliders|Decrease Link Distance | The graph edges should visibly decrease in length if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|NO | Force Graph Parameter Sliders|Increase Link Distance | The graph edges should visibly increase in length if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|NO | Force Graph Parameter Sliders|Increase Charge | The graph nodes should visibly increase attraction with each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|NO | Force Graph Parameter Sliders|Decrease Charge | The graph nodes should visibly decrease attraction with each other if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|NO | Force Graph Parameter Sliders|Increase Charge Distance | The graph nodes should visibly increase charge distance if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|NO | Force Graph Parameter Sliders|Decrease Charge Distance | The graph nodes should visibly decrease charge distance if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|NO | Force Graph Parameter Sliders|Increase Gravity | The graph response to gravity should visibly increase if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|NO | Force Graph Parameter Sliders|Decrease Gravity | The graph response to gravity should visibly decrease if Lock Force Graph Parameters is unchecked and  if there is a graph loaded.|
|NO | D-Pad Control|Click Right Arrow | The graph should shift to the left if there is a graph loaded and if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Left Arrow | The graph should shift to the right if there is a graph loaded and if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Up Arrow | The graph should shift down if there is a graph loaded and if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Down Arrow | The graph should shift up if there is a graph loaded and if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Center Button | The graph should move to the center if there is a graph loaded and if "Restrict Graph to Viewport" is Unchecked.|
|NO | Zoom Slider|Increase Zoom Level | The graph should zoom in if there is a graph loaded|
|NO | Zoom Slider|Decrease Zoom Level | The graph should zoom out if there is a graph loaded|
|NO | Edit Menu -> Preferences|Select "Format edges based on optimized weight parameters" | GRNsight should format edges based on optimized weight parameters when a graph is loaded|
|NO | Edit Menu -> Preferences|Select "Default to black edges with regular arrowheads" | GRNsight should default to black edges with regular arrowheads when a graph is loaded|
|YES | Load Graph|None | GRNsight should have no graph in the viewport|
|YES | Load Graph|File Menu -> Open | GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.|
|YES | Load Graph|File Menu -> Import SIF | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|YES | Load Graph|File Menu -> Import GraphML | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|YES | Load Graph|Demo Menu -> Demo #1 | GRNsight should generate an unweighted network graph from Demo #1|
|YES | Load Graph|Demo Menu -> Demo #2 | GRNsight should generate a weighted network graph from Demo #2|
|YES | Load Graph|Demo Menu -> Demo #3 | GRNsight should generate an unweighted network graph from Demo #3|
|YES | Load Graph|Demo Menu -> Demo #4 | GRNsight should generate a weighted network graph from Demo #4|

## Test 1
Instructions:
- Load Graph - None
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 2
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 3
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 4
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 5
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 6
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 7
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 8
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 9
Instructions:
- Load Graph - None
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 10
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 11
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 12
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 13
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 14
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 15
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 16
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 17
Instructions:
- Load Graph - None
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 18
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 19
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 20
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 21
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 22
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 23
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 24
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 25
Instructions:
- Load Graph - None
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 26
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 27
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 28
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 29
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 30
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 31
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 32
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 33
Instructions:
- Load Graph - None
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 34
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 35
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 36
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 37
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 38
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 39
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 40
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.

## Test 41
Instructions:
- Load Graph - None
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 42
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 43
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 44
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 45
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 46
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 47
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 48
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 49
Instructions:
- Load Graph - None
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 50
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 51
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 52
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 53
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 54
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 55
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 56
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 57
Instructions:
- Load Graph - None
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 58
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 59
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 60
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 61
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 62
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 63
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 64
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 65
Instructions:
- Load Graph - None
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 66
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 67
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 68
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 69
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 70
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 71
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 72
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 73
Instructions:
- Load Graph - None
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 74
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 75
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 76
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 77
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 78
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 79
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 80
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.

## Test 81
Instructions:
- Load Graph - None
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 82
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 83
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 84
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 85
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 86
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 87
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 88
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 89
Instructions:
- Load Graph - None
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 90
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 91
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 92
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 93
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 94
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 95
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 96
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 97
Instructions:
- Load Graph - None
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 98
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 99
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 100
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 101
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 102
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 103
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 104
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 105
Instructions:
- Load Graph - None
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 106
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 107
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 108
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 109
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 110
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 111
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 112
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 113
Instructions:
- Load Graph - None
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 114
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 115
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 116
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 117
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 118
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 119
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 120
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.

## Test 121
Instructions:
- Load Graph - None
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 122
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 123
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 124
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 125
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 126
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 127
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 128
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 129
Instructions:
- Load Graph - None
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 130
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 131
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 132
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 133
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 134
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 135
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 136
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 137
Instructions:
- Load Graph - None
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 138
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 139
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 140
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 141
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 142
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 143
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 144
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 145
Instructions:
- Load Graph - None
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 146
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 147
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 148
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 149
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 150
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 151
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 152
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 153
Instructions:
- Load Graph - None
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 154
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 155
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 156
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 157
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 158
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 159
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 160
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.

## Test 161
Instructions:
- Load Graph - None
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 162
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 163
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 164
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 165
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 166
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 167
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 168
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Keep as Detected
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 169
Instructions:
- Load Graph - None
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 170
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 171
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 172
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 173
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 174
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 175
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 176
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Small"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 177
Instructions:
- Load Graph - None
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 178
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 179
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 180
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 181
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 182
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 183
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 184
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Medium"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 185
Instructions:
- Load Graph - None
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 186
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 187
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 188
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 189
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 190
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 191
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 192
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Large"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 193
Instructions:
- Load Graph - None
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 194
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 195
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 196
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 197
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 198
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 199
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 200
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Fit to Window"
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.

## Test 201
Instructions:
- Load Graph - None
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 202
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 203
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 204
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 205
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 206
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 207
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 208
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Keep as Detected
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 209
Instructions:
- Load Graph - None
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 210
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 211
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 212
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 213
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 214
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 215
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 216
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Small"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to small
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 217
Instructions:
- Load Graph - None
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 218
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 219
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 220
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 221
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 222
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 223
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 224
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Medium"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to medium
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 225
Instructions:
- Load Graph - None
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 226
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 227
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 228
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 229
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 230
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 231
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 232
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Large"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size shoulbe set to large
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 233
Instructions:
- Load Graph - None
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should have no graph in the viewport
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 234
Instructions:
- Load Graph - File Menu -> Open
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 235
Instructions:
- Load Graph - File Menu -> Import SIF
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 236
Instructions:
- Load Graph - File Menu -> Import GraphML
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 237
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #1
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 238
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #2
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 239
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate an unweighted network graph from Demo #3
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

## Test 240
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Viewport Size - Select "Fit to Window"
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"

Results:
- GRNsight should generate a weighted network graph from Demo #4
-  The viewport size should be automatically set to the size of the window
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.

