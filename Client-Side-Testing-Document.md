# Overview
Client side testing ensures that the GRNsight web application predictably and consistently responds to user interaction. All allowable "User Actions" are documented in the file `data.json` located in documents > developer_documents > testing_script_generator. A client side testing script has been written so that a subset of allowable GRNsight User Actions can be selected to automatically generate client side tests. 

# `data.json`
This JSON file should be updated when new features are added to GRNsight. Each "User Action" is modeled as an object in the array and must adhere to the following syntax:

```javascript
[
  ...
    {
        "title": "Format Menu",
        "text": "The edge weight should",
        "options": {
            "Select \"Show With Mouse Over\"": "display when user mouses over an edge.",
            "Select \"Always Show Edge Weights\"": "always be visible.",
            "Select \"Never Show Edge Weights\"": "not be displayed."
        },
        "included": true // This action will be included in the testing script generator. 
    },
    {
        "title": "Zoom Slider",
        "text": "The graph should",
        "options": {
            "NULL": "don't manipulate the slider", // Use the "NULL" option when NOT doing an action is an option.
            "Increase Zoom Level": "zoom in (get larger)", 
            "Decrease Zoom Level": "zoom out (get smaller)"
        },
        "included": false //  This action will be omitted from the testing script generator.
    }
  ...
]
```

# Generating a New Testing Document
1. Modify the data.json file to reflect the User Actions to generate the tests for.
2. In the testing_script_generator folder run `node testing-script-generator.js`. This generates a markdown and pdf file containing the client side tests.

# Example

| Included in Testing Protocol  | GRNsight Option |  User Action | Result | 
| --------------- | ------ | ------- | ------ | 
|YES | Load Graph|None | GRNsight should have no graph in the viewport|
|YES | Load Graph|File Menu -> Open | GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file|
|YES | Load Graph|File Menu -> Import SIF | GRNsight should lay out a network graph from the SIF file if there are no errors in the file|
|YES | Load Graph|File Menu -> Import GraphML | GRNsight should lay out a network graph from the GraphML file if there are no errors in the file|
|YES | Load Graph|Demo Menu -> Demo #1 | GRNsight should lay out an unweighted network graph from Demo #1|
|YES | Load Graph|Demo Menu -> Demo #2 | GRNsight should lay out a weighted network graph from Demo #2|
|YES | Load Graph|Demo Menu -> Demo #3 | GRNsight should lay out an unweighted network graph from Demo #3|
|YES | Load Graph|Demo Menu -> Demo #4 | GRNsight should lay out a weighted network graph from Demo #4|
|NO | File Menu -> Reload|Select | The graph should center, zoom to 100%, and reapply the force graph parameters|
|NO | File Menu -> Export Data|Select "To Unweighted SIF" | GRNsight should export an unweighted SIF file from the graph currently loaded|
|NO | File Menu -> Export Data|Select "To Weighted SIF" | GRNsight should export a weighted SIF file from the graph currently loaded|
|NO | File Menu -> Export Data|Select "To Unweighted GraphML" | GRNsight should export an unweighted GraphML file from the graph currently loaded|
|NO | File Menu -> Export Data|Select "To Weighted GraphML" | GRNsight should export a weighted GraphML file from the graph currently loaded|
|NO | File Menu -> Print|Select | GRNsight should open the Print Dialogue Box|
|NO | Edit Menu -> Preferences|Select "Format edges based on optimized weight parameters" | GRNsight should format edges based on optimized weight parameters|
|NO | Edit Menu -> Preferences|Select "Default to black edges with regular arrowheads" | GRNsight should default to black edges with regular arrowheads|
|YES | Format Menu|Check "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be disabled.|
|YES | Format Menu|Uncheck "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be enabled.|
|NO | Format Menu|Select "Reset Force Graph Parameters" |  revert to the default values, if Lock Force Graph Parameters is unchecked|
|NO | Format Menu|Click "Undo Reset" | The Force Graph Parameter sliders should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
|YES | Format Menu|Select "Show With Mouse Over" | The edge weight should display when user mouses over an edge.|
|YES | Format Menu|Select "Always Show Edge Weights" | The edge weight should always be visible.|
|YES | Format Menu|Select "Never Show Edge Weights" | The edge weight should not be displayed.|
|NO | Help Menu|Select "Getting Started" | GRNsight should open the GRNsight documentation page|
|NO | Help Menu|Select "GRNsight Wiki" | GRNsight should open the GRNsight wiki page|
|NO | Help Menu|Select "About GRNsight" | GRNsight should open the About GRNsight page|
|NO | Force Graph Parameter Sliders|Keep at Default Values |  The graph should be laid out according to the default values of the force graph parameter sliders|
|NO | Force Graph Parameter Sliders|Decrease Link Distance |  The graph's edges should visibly decrease in length if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Increase Link Distance |  The graph's edges should visibly increase in length if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Increase Charge |  The graph's nodes should visibly increase attraction to each other if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Decrease Charge |  The graph's nodes should visibly decrease attraction to each other if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Increase Charge Distance |  The graph's nodes should visibly increase attraction to each other if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Decrease Charge Distance |  The graph's nodes should visibly decrease attraction to each other if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Increase Gravity |  The graph's nodes should more tightly cluster together towards the center of the graph if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Decrease Gravity |  The graph's nodes should expand away from the center of the graph if Lock Force Graph Parameters is unchecked|
|NO | Lock Force Graph Parameters CheckBox|Check | The Force Graph Parameter sliders should be disabled.|
|NO | Lock Force Graph Parameters CheckBox|Uncheck | The Force Graph Parameter sliders should be enabled.|
|NO | Reset Force Graph Parameters Button|Click | The Force Graph Parameter sliders should revert to the default values, if Lock Force Graph Parameters is unchecked.|
|NO | Undo Reset Button|Click | The Force Graph Parameter sliders should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
|NO | Restrict Graph to Viewport|Check | The graph bounding box should always be contained within the viewport.|
|NO | Restrict Graph to Viewport|Uncheck | The graph bounding box should be allowed to extend past the viewport|
|YES | Viewport Size|Keep as Detected |  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.|
|YES | Viewport Size|Select "Small" |  The viewport size should be set to small|
|YES | Viewport Size|Select "Medium" |  The viewport size should be set to medium|
|YES | Viewport Size|Select "Large" |  The viewport size should be set to large|
|YES | Viewport Size|Select "Fit to Window" |  The viewport size should automatically be set to the size of the browser window|
|NO | Hide/Show Edge Weights|Select "Show With Mouse Over" |  A single edge weight should display when user mouses over a single edge.|
|NO | Hide/Show Edge Weights|Select "Always Show Edge Weights" |  All edge weights should always be visible.|
|NO | Hide/Show Edge Weights|Select "Never Show Edge Weights" |  No edge weights should be visible.|
|NO | Set Normalization Factor|Enter a Number in the Box and Click "Set Normalization Factor" button | The graph should reload with the new normalization factor applied to its edge weight thicknesses|
|NO | Reset Normalization Parameters Button|Click | The graph should reset to its default normalization factor and reload the graph|
|NO | Gray Threshold Slider|Change the Grey Threshold Value | The graph should reload, with edges that fall below the threshold value colored gray|
|NO | D-Pad Control|Click Right Arrow | The graph should shift to the left if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Left Arrow | The graph should shift to the right if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Up Arrow | The graph should shift down if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Down Arrow | The graph should shift up if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Center Button | The graph should move to the center of the bounding box (note that it is not the same thing as the viewport if "Restrict Graph to Viewport" is Unchecked.|
|NO | Zoom Slider|Increase Zoom Level | The graph should zoom in (get larger)|
|NO | Zoom Slider|Decrease Zoom Level | The graph should zoom out (get smaller)|

# Client Side Tests
## Test 1
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 2
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 3
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 4
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 5
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 6
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 7
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 8
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 9
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 10
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 11
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 12
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 13
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 14
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 15
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 16
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 17
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 18
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 19
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 20
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 21
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 22
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 23
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 24
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 25
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 26
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 27
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 28
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 29
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 30
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 31
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 32
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 33
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 34
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 35
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 36
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 37
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 38
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 39
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 40
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 41
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 42
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 43
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 44
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 45
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 46
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 47
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 48
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Keep as Detected

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.

## Test 49
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 50
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 51
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 52
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 53
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 54
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 55
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 56
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 57
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 58
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 59
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 60
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 61
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 62
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 63
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 64
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to small

## Test 65
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 66
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 67
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 68
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 69
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 70
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 71
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 72
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 73
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 74
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 75
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 76
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 77
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 78
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 79
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 80
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to small

## Test 81
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 82
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 83
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 84
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 85
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 86
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 87
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 88
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 89
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 90
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 91
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 92
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 93
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 94
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 95
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 96
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Small"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to small

## Test 97
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 98
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 99
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 100
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 101
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 102
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 103
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 104
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 105
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 106
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 107
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 108
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 109
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 110
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 111
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 112
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to medium

## Test 113
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 114
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 115
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 116
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 117
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 118
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 119
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 120
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 121
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 122
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 123
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 124
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 125
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 126
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 127
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 128
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to medium

## Test 129
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 130
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 131
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 132
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 133
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 134
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 135
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 136
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 137
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 138
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 139
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 140
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 141
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 142
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 143
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 144
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Medium"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to medium

## Test 145
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 146
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 147
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 148
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 149
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 150
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 151
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 152
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 153
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 154
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 155
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 156
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 157
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 158
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 159
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 160
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should be set to large

## Test 161
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 162
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 163
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 164
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 165
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 166
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 167
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 168
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 169
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 170
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 171
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 172
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 173
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 174
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 175
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 176
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should be set to large

## Test 177
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 178
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 179
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 180
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 181
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 182
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 183
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 184
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 185
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 186
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 187
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 188
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 189
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 190
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 191
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 192
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Large"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should be set to large

## Test 193
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 194
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 195
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 196
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 197
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 198
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 199
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 200
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 201
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 202
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 203
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 204
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 205
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 206
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 207
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 208
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Show With Mouse Over"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should display when user mouses over an edge.
-  The viewport size should automatically be set to the size of the browser window

## Test 209
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 210
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 211
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 212
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 213
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 214
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 215
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 216
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 217
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 218
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 219
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 220
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 221
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 222
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 223
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 224
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Always Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should always be visible.
-  The viewport size should automatically be set to the size of the browser window

## Test 225
Instructions:
- Load Graph - None
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 226
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 227
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 228
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 229
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 230
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 231
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 232
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Check "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be disabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 233
Instructions:
- Load Graph - None
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should have no graph in the viewport
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 234
Instructions:
- Load Graph - File Menu -> Open
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 235
Instructions:
- Load Graph - File Menu -> Import SIF
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the SIF file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 236
Instructions:
- Load Graph - File Menu -> Import GraphML
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a network graph from the GraphML file if there are no errors in the file
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 237
Instructions:
- Load Graph - Demo Menu -> Demo #1
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #1
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 238
Instructions:
- Load Graph - Demo Menu -> Demo #2
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #2
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 239
Instructions:
- Load Graph - Demo Menu -> Demo #3
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out an unweighted network graph from Demo #3
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

## Test 240
Instructions:
- Load Graph - Demo Menu -> Demo #4
- Format Menu - Uncheck "Lock Force Graph Parameters"
- Format Menu - Select "Never Show Edge Weights"
- Viewport Size - Select "Fit to Window"

Results:
- GRNsight should lay out a weighted network graph from Demo #4
- The Force Graph Parameter sliders should be enabled.
- The edge weight should not be displayed.
-  The viewport size should automatically be set to the size of the browser window

