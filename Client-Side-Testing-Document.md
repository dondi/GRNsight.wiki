# Overview
Client side testing ensures that the GRNsight web application predictably and consistently responds to user interaction. All allowable "User Actions" are documented in the file `featureList.json` located in documents > developer_documents > testing_script_generator. A client side testing script has been written so that a subset of allowable GRNsight User Actions can be selected to automatically generate client side tests. 

# `featureList.json`
This JSON file should be updated when new features are added to GRNsight. Each "User Action" is modeled as an object in the array and must adhere to the following syntax:

```javascript
[
  ...
    // Each user interaction group is modeled as a JSON object.
    // For example, this object describes the three button options for edge weights in the Format Menu.
    {
        "title": "Format Menu",
        "text": "The edge weight should",
        "options": {
            "Select \"Show With Mouse Over\"": "display when user mouses over an edge.",
            "Select \"Always Show Edge Weights\"": "always be visible.",
            "Select \"Never Show Edge Weights\"": "not be displayed."
        },
        "included": true, // Includes this interaction group when generating tests.
        "availability": {"NoGraphLoaded": true, "WeightedGraphLoaded": true, "UnWeightedGraphLoaded": true }
    }
    // The test generator programmatically creates sentences to describe the instruction and the result from this object.
    // The instruction sentence is created by combining the "title" value with the key of a property in the options object.
    // For example, the first instruction generated will be "Format Menu - Select "Show with Mouse Over""
    // The result sentence is created by combining the "text" value with the value of a property in the options object.
    // The corresponding result for the first instruction will read as follows:
    // "The edge weight should display when user mouses over an edge"
  ...
]
```
Optionally, a "conditional" may be specified, which will be appended to the end of the result sentence. For example, the node coloring functionality only exists when the input workbook contains expression data. Thus, in the `featureList.json`, user interaction objects for node coloring include an optional property with key "conditional".

```
    {
        "title": "Node Coloring Menu - Top Dataset",
        "text": "The top half of each node should be colored using data from",
        "options": {
            "Keep Default Selection": "the first expression dataset detected in the input workbook",
            "Select Top Dataset from Dropdown List": "the selected dataset"
        },
        "included": true,
        "conditional": "if expression data sheets are present in input workbook",
        "availability": {"NoGraphLoaded": false, "WeightedGraphLoaded": true, "UnWeightedGraphLoaded": true }
    },
```

Thus, the first instruction/result pair generated from this object will be:
- Node Coloring Menu - Top Dataset - Keep Default Selection
- The top half of each node should be colored using data from the first expression dataset detected in the input workbook, if expression data sheets are present in input workbook

# Generating a New Testing Document
1. Modify the `featureList.json` file to reflect the User Actions to generate the tests for.
2. In the testing_script_generator folder run `node testing-script-generator.js`. This generates a markdown and pdf file containing the client side tests.
3. Copy/Paste the contents of the generated `GRNsightTestingDocument.md` below.

# GRNsight Client Side Testing Script Report
## GRNsight Client Side Testing Overview
Last Updated: 2018-05-18

| Index (just for this table to facilitate reading) | Included in Testing Protocol  | GRNsight Option |  User Action | Result | 
| --- | --------------- | ------ | ------- | ------ | 
| 1 |NO | Load GRNsight webpage |None | GRNsight should have no graph in the viewport|
| 2 |NO | Dropdown Menu: File -> Open| Select, choose file from File Upload dialog | GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file|
| 3 |NO | Dropdown Menu: File -> Reload| Select | The graph should center, zoom to 100%, and reapply the force graph parameters (note: see issue #600)|
| 4 |NO | Dropdown Menu: File -> Import SIF| Select, choose file from File Upload dialog | GRNsight should lay out a network graph from the SIF file if there are no errors in the file|
| 5 |NO | Dropdown Menu: File -> Import GraphML | Select, choose file from File Upload dialog | GRNsight should lay out a network graph from the GraphML file if there are no errors in the file|
| 6 |NO | Dropdown Menu: File -> Export Data|Select "To Unweighted SIF" | GRNsight should export an unweighted SIF file from the graph currently loaded|
| 7 |NO | Dropdown Menu: File -> Export Data|Select "To Weighted SIF" | GRNsight should export a weighted SIF file from the graph currently loaded, only if a weighted graph is loaded, see issue #441)|
| 8 |NO | Dropdown Menu: File -> Export Data|Select "To Unweighted GraphML" | GRNsight should export an unweighted GraphML file from the graph currently loaded|
| 9 |NO | Dropdown Menu: File -> Export Data|Select "To Weighted GraphML" | GRNsight should export a weighted GraphML file from the graph currently loaded, only if a weighted graph is loaded, see issue #441)|
| 10 |NO | Dropdown Menu: File -> Print|Select | GRNsight should open the Print Dialogue Box|
| 11 |YES | Dropdown Menu: View -> Viewport Size|Keep as Detected |  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.|
| 12 |YES | Dropdown Menu: View -> Viewport Size|Check "Small" |  The viewport size should be set to small|
| 13 |YES | Dropdown Menu: View -> Viewport Size|Check "Medium" |  The viewport size should be set to medium|
| 14 |YES | Dropdown Menu: View -> Viewport Size|Check "Large" |  The viewport size should be set to large|
| 15 |YES | Dropdown Menu: View -> Viewport Size|Check "Fit to Window" |  The viewport size should automatically be set to the size of the browser window|
| 16 |NO | Sidebar Menu: Viewport Size|Keep as Detected |  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.|
| 17 |NO | Sidebar Menu: Viewport Size|Select "Small" |  The viewport size should be set to small|
| 18 |NO | Sidebar Menu: Viewport Size|Select "Medium" |  The viewport size should be set to medium|
| 19 |NO | Sidebar Menu: Viewport Size|Select "Large" |  The viewport size should be set to large|
| 20 |NO | Sidebar Menu: Viewport Size|Select "Fit to Window" |  The viewport size should automatically be set to the size of the browser window|
| 21 |YES | Dropdown Menu: View -> Restrict Graph to Viewport|Check | The viewport should always be contained within the viewport.|
| 22 |YES | Dropdown Menu: View -> Restrict Graph to Viewport|Uncheck | The viewport should be allowed to extend past the viewport|
| 23 |NO | Sidebar Menu: Restrict Graph to Viewport Checkbox|Check | The graph bounding box should always be contained within the viewport.|
| 24 |NO | Sidebar Menu: Restrict Graph to Viewport Checkbox|Uncheck | The graph bounding box should be allowed to extend past the viewport|
| 25 |NO | Dropdown Menu: View -> Zoom|Enter Zoom Value, then Press Enter | The viewport should should zoom according to the value|
| 26 |NO | Viewport Menu: Zoom Slider|Increase Zoom Level | The graph should zoom in (get larger)|
| 27 |NO | Viewport Menu: Zoom Slider|Decrease Zoom Level | The graph should zoom out (get smaller)|
| 28 |NO | Dropdown Menu: Layout -> Graph Options|Keep at Default | The graph should be in force graph layout by default|
| 29 |NO | Dropdown Menu: Layout -> Graph Options|Grid Layout | The graph should apply grid layout|
| 30 |NO | Dropdown Menu: Layout -> Graph Options|Force Graph | The graph should apply force graph layout|
| 31 |YES | Sidebar Menu: Grid Layout|Keep at Default | The graph should default to force graph layout|
| 32 |YES | Sidebar Menu: Grid Layout|Click Grid Layout Button | The graph should change to grid layout|
| 33 |YES | Sidebar Menu: Grid Layout|Click Force Graph Layout Button | The graph should change to force graph layout|
| 34 |NO | Dropdown Menu: Layout -> Lock Force Graph Parameters|Check "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be disabled.|
| 35 |NO | Dropdown Menu: Layout -> Lock Force Graph Parameters|Uncheck "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be enabled.|
| 36 |NO | Sidebar Menu: Lock Force Graph Parameters Checkbox|Check | The Force Graph Parameter sliders should be disabled.|
| 37 |NO | Sidebar Menu: Lock Force Graph Parameters Checkbox|Uncheck | The Force Graph Parameter sliders should be enabled.|
| 38 |NO | Dropdown Menu: Layout -> Reset Force Graph Parameters|Click "Reset Force Graph Parameters" | The force graph parameters should revert to the default values, if Lock Force Graph Parameters is unchecked|
| 39 |NO | Dropdown Menu: Layout -> Undo Reset|Click "Undo Reset" | The force graph parameters should return to the values they had before the Undo Reset button (or menu item) was selected, if Undo Reset is enabled.|
| 40 |NO | Sidebar Menu: Reset Force Graph Parameters Button|Click | The Force Graph Parameter sliders should revert to the default values, if Lock Force Graph Parameters is unchecked.|
| 41 |NO | Sidebar Menu: Undo Reset Button|Click | The Force Graph Parameter sliders should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
| 42 |NO | Dropdown Menu: Layout -> Link Distance|Input Value, then Press Enter |  The graph's edges should visibly change in length to the value entered if Lock Force Graph Parameters is unchecked|
| 43 |NO | Dropdown Menu: Layout -> Charge|Input Value, then Press Enter |  The graph's nodes should visibly change it's level of attraction to each other to the value entered if Lock Force Graph Parameters is unchecked|
| 44 |NO | Sidebar Menu: Force Graph Parameter Sliders|Keep at Default Values |  The graph should be laid out according to the default values of the force graph parameter sliders|
| 45 |NO | Sidebar Menu: Force Graph Parameter Sliders|Decrease Link Distance |  The graph's edges should visibly decrease in length if Lock Force Graph Parameters is unchecked|
| 46 |NO | Sidebar Menu: Force Graph Parameter Sliders|Increase Link Distance |  The graph's edges should visibly increase in length if Lock Force Graph Parameters is unchecked|
| 47 |NO | Sidebar Menu: Force Graph Parameter Sliders|Increase Charge |  The graph's nodes should visibly increase attraction to each other if Lock Force Graph Parameters is unchecked|
| 48 |NO | Sidebar Menu: Force Graph Parameter Sliders|Decrease Charge |  The graph's nodes should visibly decrease attraction to each other if Lock Force Graph Parameters is unchecked|
| 49 |NO | Sidebar Menu: Node Coloring Toggle Button|Keep at Default |  Nodes should be colored and button text should be 'Disable Node Coloring', if expression data sheets are present in input workbook|
| 50 |NO | Sidebar Menu: Node Coloring Toggle Button|Click 'Disable Node Coloring' |  Nodes should be white and button text should be 'Enable Node Coloring', if expression data sheets are present in input workbook|
| 51 |NO | Sidebar Menu: Node Coloring Toggle Button|Click 'Enable Node Coloring' |  Nodes should be colored and button text should be 'Disable Node Coloring', if expression data sheets are present in input workbook|
| 52 |YES | Dropdown Menu: Node -> Disable Node Coloring|Check |  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook|
| 53 |YES | Dropdown Menu: Node -> Disable Node Coloring|Uncheck |  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook|
| 54 |NO | Sidebar Menu: Top Dataset|Keep Default Selection | The top half of each node should be colored using data from the first expression dataset detected in the input workbook, if expression data sheets are present in input workbook|
| 55 |NO | Sidebar Menu: Top Dataset|Select Top Dataset from Dropdown List | The top half of each node should be colored using data from the selected dataset, if expression data sheets are present in input workbook|
| 56 |NO | Dropdown Menu: Node -> Select Top Dataset|Keep Default Selection | The top half of each node should be colored using data from the first expression dataset detected in the input workbook, if expression data sheets are present in input workbook|
| 57 |NO | Dropdown Menu: Node -> Select Top Dataset|Check New Top Dataset from Dropdown List | The top half of each node should be colored using data from the selected dataset, if expression data sheets are present in input workbook|
| 58 |NO | Sidebar Menu: Bottom Dataset|Keep Default Selection | The bottom half of each node should be colored using data from the same dataset as the top dataset, if expression data sheets are present in input workbook|
| 59 |NO | Sidebar Menu: Bottom Dataset|Select Bottom Dataset from Dropdown List | The bottom half of each node should be colored using data from the selected dataset, if expression data sheets are present in input workbook|
| 60 |NO | Dropdown Menu: Node -> Select Bottom Dataset|Keep Default Selection | The bottom half of each node should be colored using data from the same dataset as the top dataset, if expression data sheets are present in input workbook|
| 61 |NO | Dropdown Menu: Node -> Select Bottom Dataset|Check New Bottom Dataset from Dropdown List | The bottom half of each node should be colored using data from the selected dataset, if expression data sheets are present in input workbook|
| 62 |NO | Sidebar Menu: Log Fold Change Max Value|Keep Default Value | The node coloring visualization's color intensity should default to having a Log Fold Change Max Value of 3, if expression data sheets are present in input workbook|
| 63 |NO | Sidebar Menu: Log Fold Change Max Value|Increase Log Fold Change Max Value | The node coloring visualization's color intensity should decrease, if expression data sheets are present in input workbook|
| 64 |NO | Sidebar Menu: Log Fold Change Max Value|Decrease Log Fold Change Max Value | The node coloring visualization's color intensity should increase, if expression data sheets are present in input workbook|
| 65 |NO | Dropdown Menu: Node -> Log Fold Change Max Value|Keep Default Value | The node coloring visualization's color intensity should default to having a Log Fold Change Max Value of 3, if expression data sheets are present in input workbook|
| 66 |NO | Dropdown Menu: Node -> Log Fold Change Max Value|Increase Log Fold Change Max Value | The node coloring visualization's color intensity should decrease, if expression data sheets are present in input workbook|
| 67 |NO | Dropdown Menu: Node -> Log Fold Change Max Value|Decrease Log Fold Change Max Value | The node coloring visualization's color intensity should increase, if expression data sheets are present in input workbook|
| 68 |NO | Sidebar Menu: Average Replicates Values (Top Dataset)|Check | GRNsight should average replicate values for top dataset, if expression data sheets are present in input workbook|
| 69 |NO | Sidebar Menu: Average Replicates Values (Top Dataset)|Uncheck | GRNsight should not average replicate values for top dataset, if expression data sheets are present in input workbook|
| 70 |NO | Dropdown Menu: Node -> Average Replicates Values (Top Dataset)|Check | GRNsight should average replicate values for top dataset, if expression data sheets are present in input workbook|
| 71 |NO | Dropdown Menu: Node -> Average Replicates Values (Top Dataset)|Uncheck | GRNsight should not average replicate values for top dataset, if expression data sheets are present in input workbook|
| 72 |NO | Sidebar Menu: Average Replicates Values (Bottom Dataset)|Check | GRNsight should average replicate values for bottom dataset, if expression data sheets are present in input workbook|
| 73 |NO | Sidebar Menu: Average Replicates Values (Bottom Dataset)|Uncheck | GRNsight should not average replicate values for bottom dataset, if expression data sheets are present in input workbook|
| 74 |NO | Dropdown Menu: Node -> Average Replicates Values (Bottom Dataset)|Check | GRNsight should average replicate values for bottom dataset, if expression data sheets are present in input workbook|
| 75 |NO | Dropdown Menu: Node -> Average Replicates Values (Bottom Dataset)|Uncheck | GRNsight should not average replicate values for bottom dataset, if expression data sheets are present in input workbook|
| 76 |NO | Dropdown Menu: Edge|Select "Format edges based on optimized weight parameters" | GRNsight should format edges based on optimized weight parameters|
| 77 |NO | Dropdown Menu: Edge|Select "Default to black edges with regular arrowheads" | GRNsight should default to black edges with regular arrowheads|
| 78 |NO | Sidebar Menu: Hide/Show Edge Weights|Select "Show With Mouse Over" |  A single edge weight should display when user mouses over a single edge.|
| 79 |NO | Sidebar Menu: Hide/Show Edge Weights|Select "Always Show Edge Weights" |  All edge weights should always be visible.|
| 80 |NO | Sidebar Menu: Hide/Show Edge Weights|Select "Never Show Edge Weights" |  No edge weights should be visible.|
| 81 |NO | Dropdown Menu: Edge -> Hide/Show Edge Weights|Check "Show With Mouse Over" |  A single edge weight should display when user mouses over a single edge.|
| 82 |NO | Dropdown Menu: Edge -> Hide/Show Edge Weights|Check "Always Show Edge Weights" |  All edge weights should always be visible.|
| 83 |NO | Dropdown Menu: Edge -> Hide/Show Edge Weights|Check "Never Show Edge Weights" |  No edge weights should be visible.|
| 84 |NO | Sidebar Menu: Edge Weight Normalization Factor|Enter a Number in the Box and Click "Set Factor" button | The graph should reload with the new normalization factor applied to its edge weight thicknesses; see issue #600|
| 85 |NO | Dropdown Menu: Edge -> Edge Weight Normalization Factor|Enter a Number in the Box and Press Enter | The graph should reload with the new normalization factor applied to its edge weight thicknesses; see issue #600|
| 86 |NO | Sidebar Menu: Reset Factor Button|Click | The graph should reset to its default normalization factor and reload the graph; see issue #600|
| 87 |NO | Dropdown Menu: Edge -> Reset Edge Weight Normalization|Click | The graph should reset to its default normalization factor and reload the graph; see issue #600|
| 88 |NO | Sidebar Menu: Gray Threshold Slider|Change the Grey Threshold Value | The graph should reload, with edges that fall below the threshold value colored gray; see issue #600|
| 89 |NO | Dropdown Menu: Edge -> Gray Threshold Input Box|Change the Grey Threshold Value and Press Enter | The graph should reload, with edges that fall below the threshold value colored gray; see issue #600|
| 90 |NO | Sidebar Menu: Show Grey Edges as Dashed Checkbox|Uncheck | The graph should show gray lines as solid lines; see issue #600|
| 91 |NO | Sidebar Menu: Show Grey Edges as Dashed Checkbox|Check | The graph should show gray lines as dashed lines; see issue #600|
| 92 |NO | Dropdown Menu: Edge -> Show Grey Edges as Dashed|Uncheck | The graph should show gray lines as solid lines; see issue #600|
| 93 |NO | Dropdown Menu: Edge -> Show Grey Edges as Dashed|Check | The graph should show gray lines as dashed lines; see issue #600|
| 94 |NO | Dropdown Menu: Help|Select "Getting Started" | GRNsight should open the GRNsight documentation page|
| 95 |NO | Dropdown Menu: Help|Select "GRNsight Wiki" | GRNsight should open the GRNsight wiki page|
| 96 |NO | Dropdown Menu: Help|Select "About GRNsight" | GRNsight should open the About GRNsight page|
| 97 |NO | Dropdown Menu: Demo -> Demo #1 | Select | GRNsight should lay out an unweighted network graph from Demo #1|
| 98 |NO | Dropdown Menu: Demo -> Demo #2 | Select | GRNsight should lay out a weighted network graph from Demo #2|
| 99 |NO | Dropdown Menu: Demo -> Demo #3 | Select | GRNsight should lay out an unweighted network graph from Demo #3|
| 100 |NO | Dropdown Menu: Demo -> Demo #4 | Select | GRNsight should lay out a weighted network graph from Demo #4|
| 101 |NO | Viewport Menu: D-Pad Control|Click Right Arrow | The graph should shift to the left, if "Restrict Graph to Viewport" is Unchecked.|
| 102 |NO | Viewport Menu: D-Pad Control|Click Left Arrow | The graph should shift to the right, if "Restrict Graph to Viewport" is Unchecked.|
| 103 |NO | Viewport Menu: D-Pad Control|Click Up Arrow | The graph should shift down, if "Restrict Graph to Viewport" is Unchecked.|
| 104 |NO | Viewport Menu: D-Pad Control|Click Down Arrow | The graph should shift up, if "Restrict Graph to Viewport" is Unchecked.|
| 105 |NO | Viewport Menu: D-Pad Control|Click Center Button | The graph should move to the center of the bounding box (note that it is not the same thing as the viewport, if "Restrict Graph to Viewport" is Unchecked.|
| 106 |NO | Viewport: left-click on node|Left-click and release | Node should stop responding to physics, if force graph layout is selected.|
| 107 |NO | Viewport: left-click on node, drag, release|Left-click, drag, release | Node should move to position of mouse pointer and stay, if force graph layout is selected.|
| 108 |NO | Viewport: left-click on node|Left-click and release | Nothing should happen, if grid layout is selected.|
| 109 |NO | Viewport: left-click on node, drag, release|Left-click, drag, release | Node should move to position of mouse pointer and stay, if grid layout is selected.|
| 110 |NO | Viewport: right-click on node |Right-click | Gene page should open in a new tab.|
| 111 |NO | Viewport: left-click on blank area of viewport, drag, and release| Left-click, drag, release | Entire graph should move to location of mouse pointer and stay, if if "Restrict Graph to Viewport" is Unchecked.|


## GRNsight Function Availability Table

| GRNsight Function | No Graph Loaded | Weighted-No Node Color Graph Loaded | Unweighted-No Node Color Graph Loaded | Weighted-Node Color Graph Loaded | Unweighted-Node Color Graph Loaded 
| ----------------- | --------------- | ----------------------------------- | -------------------------------------- | ------------------------------- | ---------------------------------- |
| Load Graph - Dropdown Menu: File -> Open | YES | YES | YES | YES | YES |
| Load Graph - Dropdown Menu: File -> Import SIF | YES | YES | YES | YES | YES |
| Load Graph - Dropdown Menu: File -> Import GraphML | YES | YES | YES | YES | YES |
| Load Graph - Dropdown Menu: Demo -> Demo #1 | YES | YES | YES | YES | YES |
| Load Graph - Dropdown Menu: Demo -> Demo #2 | YES | YES | YES | YES | YES |
| Load Graph - Dropdown Menu: Demo -> Demo #3 | YES | YES | YES |  YES| YES |
| Load Graph - Dropdown Menu: Demo -> Demo #4 | YES | YES | YES | YES| YES |
| Dropdown Menu: File -> Reload - Select | NO | YES | YES | YES | YES |
| Dropdown Menu: File -> Export Data - Select "To Unweighted SIF" | NO | YES | YES | YES | YES |
| Dropdown Menu: File -> Export Data - Select "To Weighted SIF" | NO | YES | NO (issue #441) | YES | NO |
| Dropdown Menu: File -> Export Data - Select "To Unweighted GraphML" | NO | YES | YES | YES | YES |
| Dropdown Menu: File -> Export Data - Select "To Weighted GraphML" | NO | YES | NO (issue #441) | YES | NO |
| Dropdown Menu: File -> Print - Select | NO | YES | YES | YES | YES |
| Dropdown Menu: Help - Select "Getting Started" | YES | YES | YES | YES | YES |
| Dropdown Menu: Help - Select "GRNsight Wiki" | YES | YES | YES | YES | YES |
| Dropdown Menu: Help - Select "About GRNsight" | YES | YES | YES | YES | YES |
| Sidebar Menu: Force Graph Parameter Sliders - Keep at Default Values | YES | YES | YES | YES | YES |
| Sidebar Menu: Force Graph Parameter Sliders - Decrease Link Distance | YES | YES | YES | YES | YES |
| Sidebar Menu: Force Graph Parameter Sliders - Increase Link Distance | YES | YES | YES | YES | YES |
| Sidebar Menu: Force Graph Parameter Sliders - Increase Charge | YES | YES | YES | YES | YES |
| Sidebar Menu: Force Graph Parameter Sliders - Decrease Charge | YES | YES | YES | YES | YES |
| Sidebar Menu: Lock Force Graph Parameters Checkbox - Check | YES | YES | YES | YES | YES |
| Sidebar Menu: Lock Force Graph Parameters Checkbox - Uncheck | YES | YES | YES | YES | YES |
| Sidebar Menu: Reset Force Graph Parameters Button - Click | YES | YES | YES | YES | YES |
| Sidebar Menu: Undo Reset Button - Click | YES | YES | YES | YES | YES |
| Sidebar Menu: Restrict Graph to Viewport Checkbox - Check | YES | YES | YES | YES | YES |
| Sidebar Menu: Restrict Graph to Viewport Checkbox - Uncheck | YES | YES | YES | YES | YES |
| Sidebar Menu: Viewport Size - Keep as Detected | YES | YES | YES | YES | YES |
| Sidebar Menu: Viewport Size - Select "Small" | YES | YES | YES | YES | YES |
| Sidebar Menu: Viewport Size - Select "Medium" | YES | YES | YES | YES | YES |
| Sidebar Menu: Viewport Size - Select "Large" | YES | YES | YES | YES | YES |
| Sidebar Menu: Viewport Size - Select "Fit to Window" | YES | YES | YES | YES | YES |
| Dropdown Menu: Edge - Select "Format edges based on optimized weight parameters" | YES | YES | YES | YES | YES |
| Dropdown Menu: Edge - Select "Default to black edges with regular arrowheads" | YES | YES | YES | YES | YES |
| Sidebar Menu: Hide/Show Edge Weights - Select "Show With Mouse Over" | NO | YES | NO | YES | NO |
| Sidebar Menu: Hide/Show Edge Weights - Select "Always Show Edge Weights" | NO | YES | NO | YES | NO |
| Sidebar Menu: Hide/Show Edge Weights - Select "Never Show Edge Weights" | NO | YES | NO | YES | NO |
| Dropdown Menu: Edge -> Hide/Show Edge Weights - Check "Show With Mouse Over" | NO | YES | NO | YES | NO |
| Dropdown Menu: Edge -> Hide/Show Edge Weights - Check "Always Show Edge Weights" | NO | YES | NO | YES | NO |
| Dropdown Menu: Edge -> Hide/Show Edge Weights - Check "Never Show Edge Weights" | NO | YES | NO | YES | NO |
| Sidebar Menu: Edge Weight Normalization Factor - Enter a Number in the Box and Click "Set Factor" button | NO | YES | NO | YES | NO |
| Dropdown Menu: Edge -> Edge Weight Normalization Factor - Enter a Number in the Box and Press Enter | NO | YES | NO | YES | NO |
| Sidebar Menu: Reset Factor Button - Click | NO | YES | NO | YES | NO |
| Dropdown Menu: Edge -> Reset Edge Weight Normalization - Click | NO | YES | NO | YES | NO |
| Sidebar Menu: Gray Threshold Slider - Change the Grey Threshold Value | NO | YES | NO | YES | NO |
| Dropdown Menu: Edge -> Gray Threshold Input Box - Change the Grey Threshold Value and Press Enter | NO | YES | NO | YES | NO |
| Sidebar Menu: Show Grey Edges as Dashed Checkbox - Uncheck | NO | YES | NO | YES | NO |
| Sidebar Menu: Show Grey Edges as Dashed Checkbox - Check | NO | YES | NO | YES | NO |
| Dropdown Menu: Edge -> Show Grey Edges as Dashed - Uncheck | NO | YES | NO | YES | NO |
| Dropdown Menu: Edge -> Show Grey Edges as Dashed - Check | NO | YES | NO | YES | NO |
| Viewport Menu: D-Pad Control - Click Right Arrow | NO | YES | YES | YES | YES |
| Viewport Menu: D-Pad Control - Click Left Arrow | NO | YES | YES | YES | YES |
| Viewport Menu: D-Pad Control - Click Up Arrow | NO | YES | YES | YES | YES |
| Viewport Menu: D-Pad Control - Click Down Arrow | NO | YES | YES | YES | YES |
| Viewport Menu: D-Pad Control - Click Center Button | NO | YES | YES | YES | YES |
| Viewport Menu: Zoom Slider - Increase Zoom Level | NO | YES | YES | YES | YES |
| Viewport Menu: Zoom Slider - Decrease Zoom Level | NO | YES | YES | YES | YES |
| Sidebar Menu: Top Dataset - Keep Default Selection | NO | NO | NO | YES | YES |
| Sidebar Menu: Top Dataset - Select Top Dataset from Dropdown List | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Select Top Dataset - Keep Default Selection | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Select Top Dataset - Check New Top Dataset from Dropdown List | NO | NO | NO | YES | YES |
| Sidebar Menu: Bottom Dataset - Keep Default Selection | NO | NO | NO | YES | YES |
| Sidebar Menu: Bottom Dataset - Select Bottom Dataset from Dropdown List | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Select Bottom Dataset - Keep Default Selection | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Select Bottom Dataset - Check New Bottom Dataset from Dropdown List | NO | NO | NO | YES | YES |
| Sidebar Menu: Log Fold Change Max Value - Keep Default Value | NO | NO | NO | YES | YES |
| Sidebar Menu: Log Fold Change Max Value - Increase Log Fold Change Max Value | NO | NO | NO | YES | YES |
| Sidebar Menu: Log Fold Change Max Value - Decrease Log Fold Change Max Value | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Log Fold Change Max Value - Keep Default Value | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Log Fold Change Max Value - Increase Log Fold Change Max Value | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Log Fold Change Max Value - Decrease Log Fold Change Max Value | NO | NO | NO | YES | YES |
| Sidebar Menu: Average Replicates Values (Top Dataset) - Check | NO | NO | NO | YES | YES |
| Sidebar Menu: Average Replicates Values (Top Dataset) - Uncheck | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Average Replicates Values (Top Dataset) - Check | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Average Replicates Values (Top Dataset) - Uncheck | NO | NO | NO | YES | YES |
| Sidebar Menu: Average Replicates Values (Bottom Dataset) - Check | NO | NO | NO | YES | YES |
| Sidebar Menu: Average Replicates Values (Bottom Dataset) - Uncheck | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Average Replicates Values (Bottom Dataset) - Check | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Average Replicates Values (Bottom Dataset) - Uncheck | NO | NO | NO | YES | YES |
| Sidebar Menu: Node Coloring Toggle Button - Keep at Default Value | NO | NO | NO | YES | YES |
| Sidebar Menu: Disable Node Coloring Toggle Button - Click | NO | NO | NO | YES | YES |
| Sidebar Menu: Enable Node Coloring Toggle Button - Click | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Disable Node Coloring - Check | NO | NO | NO | YES | YES |
| Dropdown Menu: Node -> Disable Node Coloring - Uncheck | NO | NO | NO | YES | YES |
| Sidebar Menu: Grid Layout - Keep at Default | YES | YES | YES | YES | YES |
| Sidebar Menu: Grid Layout - Click Grid Layout Button | YES | YES | YES | YES | YES |
| Sidebar Menu: Grid Layout - Click Force Graph Layout Button | YES | YES | YES | YES | YES |
| Dropdown Menu: View -> Viewport Size - Keep as Detected | YES | YES | YES | YES | YES |
| Dropdown Menu: View -> Viewport Size - Check "Small" | YES | YES | YES | YES | YES |
| Dropdown Menu: View -> Viewport Size - Check "Medium" | YES | YES | YES | YES | YES |
| Dropdown Menu: View -> Viewport Size - Check "Large" | YES | YES | YES | YES | YES |
| Dropdown Menu: View -> Viewport Size - Check "Fit to Window" | YES | YES | YES | YES | YES |
| Dropdown Menu: View -> Restrict Graph to Viewport - Check | YES | YES | YES | YES | YES |
| Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck | YES | YES | YES | YES | YES |
| Dropdown Menu: View -> Zoom - Enter Zoom Value, then Press Enter | NO | YES | YES | YES | YES |
| Dropdown Menu: Layout -> Graph Options - Keep at Default | NO | YES | YES | YES | YES |
| Dropdown Menu: Layout -> Graph Options - Grid Layout | NO | YES | YES | YES | YES |
| Dropdown Menu: Layout -> Graph Options - Force Graph | NO | YES | YES | YES | YES |
| Dropdown Menu: Layout -> Lock Force Graph Parameters - Check "Lock Force Graph Parameters" | NO | YES | YES | YES | YES |
| Dropdown Menu: Layout -> Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters" | NO | YES | YES | YES | YES |
| Dropdown Menu: Layout -> Reset Force Graph Parameters - Click "Reset Force Graph Parameters" | YES | YES | YES | YES | YES |
| Dropdown Menu: Layout -> Undo Reset - Click "Undo Reset" | YES | YES | YES | YES | YES |
| Dropdown Menu: Layout -> Link Distance - Input Value, then Press Enter | YES | YES | YES | YES | YES |
| Dropdown Menu: Layout -> Charge - Input Value, then Press Enter | YES | YES | YES | YES | YES |
| Viewport: left-click on node stops node from responding to physics, if force graph layout is selected | NO | YES | YES | YES | YES |
| Viewport: left-click on node, drag, release moves node to position of mouse pointer | NO | YES | YES | YES | YES |
| Viewport: left-click on node does nothing, if grid layout is selected. | NO | YES | YES | YES | YES |
| Viewport: Right-click on Node Opens New Tab with Gene Information (not fully implemented yet) | NO | YES | YES | YES | YES |
| Viewport: left-click on blank area of viewport, drag, and release moves entire graph, if if "Restrict Graph to Viewport" is Unchecked.| NO | YES | YES | YES | YES |

## Client Side Tests
### Test 1
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should always be contained within the viewport.

### Test 2
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should always be contained within the viewport.

### Test 3
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should always be contained within the viewport.

### Test 4
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should always be contained within the viewport.

### Test 5
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should always be contained within the viewport.

### Test 6
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should always be contained within the viewport.

### Test 7
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to small
- The viewport should always be contained within the viewport.

### Test 8
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to small
- The viewport should always be contained within the viewport.

### Test 9
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to small
- The viewport should always be contained within the viewport.

### Test 10
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to small
- The viewport should always be contained within the viewport.

### Test 11
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to small
- The viewport should always be contained within the viewport.

### Test 12
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to small
- The viewport should always be contained within the viewport.

### Test 13
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to medium
- The viewport should always be contained within the viewport.

### Test 14
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to medium
- The viewport should always be contained within the viewport.

### Test 15
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to medium
- The viewport should always be contained within the viewport.

### Test 16
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to medium
- The viewport should always be contained within the viewport.

### Test 17
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to medium
- The viewport should always be contained within the viewport.

### Test 18
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to medium
- The viewport should always be contained within the viewport.

### Test 19
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to large
- The viewport should always be contained within the viewport.

### Test 20
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to large
- The viewport should always be contained within the viewport.

### Test 21
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to large
- The viewport should always be contained within the viewport.

### Test 22
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to large
- The viewport should always be contained within the viewport.

### Test 23
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to large
- The viewport should always be contained within the viewport.

### Test 24
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to large
- The viewport should always be contained within the viewport.

### Test 25
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should always be contained within the viewport.

### Test 26
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should always be contained within the viewport.

### Test 27
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should always be contained within the viewport.

### Test 28
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should always be contained within the viewport.

### Test 29
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should always be contained within the viewport.

### Test 30
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Check

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should always be contained within the viewport.

### Test 31
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should be allowed to extend past the viewport

### Test 32
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should be allowed to extend past the viewport

### Test 33
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should be allowed to extend past the viewport

### Test 34
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should be allowed to extend past the viewport

### Test 35
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should be allowed to extend past the viewport

### Test 36
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Keep as Detected
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.
- The viewport should be allowed to extend past the viewport

### Test 37
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to small
- The viewport should be allowed to extend past the viewport

### Test 38
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to small
- The viewport should be allowed to extend past the viewport

### Test 39
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to small
- The viewport should be allowed to extend past the viewport

### Test 40
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to small
- The viewport should be allowed to extend past the viewport

### Test 41
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to small
- The viewport should be allowed to extend past the viewport

### Test 42
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Small"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to small
- The viewport should be allowed to extend past the viewport

### Test 43
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to medium
- The viewport should be allowed to extend past the viewport

### Test 44
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to medium
- The viewport should be allowed to extend past the viewport

### Test 45
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to medium
- The viewport should be allowed to extend past the viewport

### Test 46
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to medium
- The viewport should be allowed to extend past the viewport

### Test 47
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to medium
- The viewport should be allowed to extend past the viewport

### Test 48
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Medium"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to medium
- The viewport should be allowed to extend past the viewport

### Test 49
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to large
- The viewport should be allowed to extend past the viewport

### Test 50
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should be set to large
- The viewport should be allowed to extend past the viewport

### Test 51
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to large
- The viewport should be allowed to extend past the viewport

### Test 52
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should be set to large
- The viewport should be allowed to extend past the viewport

### Test 53
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to large
- The viewport should be allowed to extend past the viewport

### Test 54
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Large"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should be set to large
- The viewport should be allowed to extend past the viewport

### Test 55
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should be allowed to extend past the viewport

### Test 56
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Keep at Default
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should default to force graph layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should be allowed to extend past the viewport

### Test 57
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should be allowed to extend past the viewport

### Test 58
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Grid Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to grid layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should be allowed to extend past the viewport

### Test 59
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Check
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become disabled, and Node Coloring Toggle Button text in sidebar menu should read 'Enable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should be allowed to extend past the viewport

### Test 60
Instructions:
- Dropdown Menu: Node -> Disable Node Coloring - Uncheck
- Sidebar Menu: Grid Layout - Click Force Graph Layout Button
- Dropdown Menu: View -> Viewport Size - Check "Fit to Window"
- Dropdown Menu: View -> Restrict Graph to Viewport - Uncheck

Results:
-  Node coloring should become enabled, and Node Coloring Toggle Button text in sidebar menu should read 'Disable Node Coloring', if expression data sheets are present in input workbook
- The graph should change to force graph layout
-  The viewport size should automatically be set to the size of the browser window
- The viewport should be allowed to extend past the viewport



