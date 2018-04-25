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
Last Updated: 2018-04-25

| Included in Testing Protocol  | GRNsight Option |  User Action | Result |
| --------------- | ------ | ------- | ------ |
|NO | Load Graph|None | GRNsight should have no graph in the viewport|
|NO | Load Graph|File Menu -> Open | GRNsight should lay out a network graph from the Excel workbook if there are no errors in the file|
|NO | Load Graph|File Menu -> Import SIF | GRNsight should lay out a network graph from the SIF file if there are no errors in the file|
|NO | Load Graph|File Menu -> Import GraphML | GRNsight should lay out a network graph from the GraphML file if there are no errors in the file|
|NO | Load Graph|Demo Menu -> Demo #1 | GRNsight should lay out an unweighted network graph from Demo #1|
|NO | Load Graph|Demo Menu -> Demo #2 | GRNsight should lay out a weighted network graph from Demo #2|
|NO | Load Graph|Demo Menu -> Demo #3 | GRNsight should lay out an unweighted network graph from Demo #3|
|NO | Load Graph|Demo Menu -> Demo #4 | GRNsight should lay out a weighted network graph from Demo #4|
|NO | File Menu -> Reload|Select | The graph should center, zoom to 100%, and reapply the force graph parameters|
|NO | File Menu -> Export Data|Select "To Unweighted SIF" | GRNsight should export an unweighted SIF file from the graph currently loaded|
|NO | File Menu -> Export Data|Select "To Weighted SIF" | GRNsight should export a weighted SIF file from the graph currently loaded|
|NO | File Menu -> Export Data|Select "To Unweighted GraphML" | GRNsight should export an unweighted GraphML file from the graph currently loaded|
|NO | File Menu -> Export Data|Select "To Weighted GraphML" | GRNsight should export a weighted GraphML file from the graph currently loaded|
|NO | File Menu -> Print|Select | GRNsight should open the Print Dialogue Box|
|NO | Edit Menu -> Preferences|Select "Format edges based on optimized weight parameters" | GRNsight should format edges based on optimized weight parameters|
|NO | Edit Menu -> Preferences|Select "Default to black edges with regular arrowheads" | GRNsight should default to black edges with regular arrowheads|
|NO | Format Menu|Check "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be disabled.|
|NO | Format Menu|Uncheck "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be enabled.|
|NO | Format Menu|Select "Reset Force Graph Parameters" |  revert to the default values, if Lock Force Graph Parameters is unchecked|
|NO | Format Menu|Click "Undo Reset" | The Force Graph Parameter sliders should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
|NO | Format Menu|Select "Show With Mouse Over" | The edge weight should display when user mouses over an edge.|
|NO | Format Menu|Select "Always Show Edge Weights" | The edge weight should always be visible.|
|NO | Format Menu|Select "Never Show Edge Weights" | The edge weight should not be displayed.|
|NO | Help Menu|Select "Getting Started" | GRNsight should open the GRNsight documentation page|
|NO | Help Menu|Select "GRNsight Wiki" | GRNsight should open the GRNsight wiki page|
|NO | Help Menu|Select "About GRNsight" | GRNsight should open the About GRNsight page|
|NO | Force Graph Parameter Sliders|Keep at Default Values |  The graph should be laid out according to the default values of the force graph parameter sliders|
|NO | Force Graph Parameter Sliders|Decrease Link Distance |  The graph's edges should visibly decrease in length if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Increase Link Distance |  The graph's edges should visibly increase in length if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Increase Charge |  The graph's nodes should visibly increase attraction to each other if Lock Force Graph Parameters is unchecked|
|NO | Force Graph Parameter Sliders|Decrease Charge |  The graph's nodes should visibly decrease attraction to each other if Lock Force Graph Parameters is unchecked|
|NO | Lock Force Graph Parameters CheckBox|Check | The Force Graph Parameter sliders should be disabled.|
|NO | Lock Force Graph Parameters CheckBox|Uncheck | The Force Graph Parameter sliders should be enabled.|
|NO | Reset Force Graph Parameters Button|Click | The Force Graph Parameter sliders should revert to the default values, if Lock Force Graph Parameters is unchecked.|
|NO | Undo Reset Button|Click | The Force Graph Parameter sliders should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
|NO | Restrict Graph to Viewport|Check | The graph bounding box should always be contained within the viewport.|
|NO | Restrict Graph to Viewport|Uncheck | The graph bounding box should be allowed to extend past the viewport|
|NO | Viewport Size|Keep as Detected |  Upon loading or reloading the GRNsight webpage, the viewport size should be automatically detected and set to small, medium, or large, based on the size of the browser window.|
|NO | Viewport Size|Select "Small" |  The viewport size should be set to small|
|NO | Viewport Size|Select "Medium" |  The viewport size should be set to medium|
|NO | Viewport Size|Select "Large" |  The viewport size should be set to large|
|NO | Viewport Size|Select "Fit to Window" |  The viewport size should automatically be set to the size of the browser window|
|NO | Hide/Show Edge Weights|Select "Show With Mouse Over" |  A single edge weight should display when user mouses over a single edge.|
|NO | Hide/Show Edge Weights|Select "Always Show Edge Weights" |  All edge weights should always be visible.|
|NO | Hide/Show Edge Weights|Select "Never Show Edge Weights" |  No edge weights should be visible.|
|NO | Set Normalization Factor|Enter a Number in the Box and Click "Set Normalization Factor" button | The graph should reload with the new normalization factor applied to its edge weight thicknesses|
|NO | Reset Normalization Parameters Button|Click | The graph should reset to its default normalization factor and reload the graph|
|NO | Gray Threshold Slider|Change the Grey Threshold Value | The graph should reload, with edges that fall below the threshold value colored gray|
|NO | D-Pad Control|Click Right Arrow | The graph should shift to the left, if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Left Arrow | The graph should shift to the right, if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Up Arrow | The graph should shift down, if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Down Arrow | The graph should shift up, if "Restrict Graph to Viewport" is Unchecked.|
|NO | D-Pad Control|Click Center Button | The graph should move to the center of the bounding box (note that it is not the same thing as the viewport, if "Restrict Graph to Viewport" is Unchecked.|
|NO | Zoom Slider|Increase Zoom Level | The graph should zoom in (get larger)|
|NO | Zoom Slider|Decrease Zoom Level | The graph should zoom out (get smaller)|
|NO | Node Coloring Menu - Top Dataset|Keep Default Selection | The top half of each node should be colored using data from the first expression dataset detected in the input workbook, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Top Dataset|Select Top Dataset from Dropdown List | The top half of each node should be colored using data from the selected dataset, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Bottom Dataset|Keep Default Selection | The bottom half of each node should be colored using data from the same dataset as the top dataset, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Bottom Dataset|Select Bottom Dataset from Dropdown List | The bottom half of each node should be colored using data from the selected dataset, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Log Fold Change Max Value|Keep Default Value | The node coloring visualization's color intensity should default to having a Log Fold Change Max Value of 3, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Log Fold Change Max Value|Increase Log Fold Change Max Value | The node coloring visualization's color intensity should decrease, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Log Fold Change Max Value|Decrease Log Fold Change Max Value | The node coloring visualization's color intensity should increase, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Average Replicates Values (Top Dataset)|Check | GRNsight should average replicate values for top dataset, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Average Replicates Values (Top Dataset)|Uncheck | GRNsight should not average replicate values for top dataset, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Average Replicates Values (Bottom Dataset)|Check | GRNsight should average replicate values for bottom dataset, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Average Replicates Values (Bottom Dataset)|Uncheck | GRNsight should not average replicate values for bottom dataset, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Disable Node Coloring Button Toggle|Disable Node Coloring | GRNsight should not color nodes with expression data, if expression data sheets are present in input workbook|
|NO | Node Coloring Menu - Disable Node Coloring Button Toggle|Enable Node Coloring | GRNsight should color nodes with expression data, if expression data sheets are present in input workbook|
|NO | DashedLine|NULL | The graph should show gray lines as solid lines|
|NO | DashedLine|Click | The graph should show gray lines as dashed lines|
|YES | Grid Layout|NULL | The graph should default to force graph layout|
|YES | Grid Layout|Click Grid Layout Button | The graph should change to grid layout|
|YES | Grid Layout|Click Force Graph Layout Button | The graph should change back to force graph layout|
|YES | Menu - View: Viewport Size|NULL | The viewport should be medium size|
|YES | Menu - View: Viewport Size|Click Small | The viewport should be set to small viewport size|
|YES | Menu - View: Viewport Size|Click Medium | The viewport should be set to medium viewport size|
|YES | Menu - View: Viewport Size|Click Large | The viewport should be set to large viewport size|
|YES | Menu - View: Viewport Size|Click Fit To Window | The viewport should be set to size that fit to window|
|YES | Menu - View: Restrict Graph to Viewport|NULL | The viewport should not restrict graph to viewport|
|YES | Menu - View: Restrict Graph to Viewport|Click | The viewport should restrict graph to viewport|
|YES | Menu - View: Zoom|Input Value | The viewport should should zoom according to the value|
|YES | Menu - Layout: Graph Options|NULL | The graph should be in force graph layout by default|
|YES | Menu - Layout: Graph Options|Grid Layout | The graph should apply grid layout|
|YES | Menu - Layout: Graph Options|Force Graph | The graph should apply force graph layout|
|YES | Menu - Layout: Lock Force Graph Parameters|Check "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be disabled.|
|YES | Menu - Layout: Lock Force Graph Parameters|Uncheck "Lock Force Graph Parameters" | The Force Graph Parameter sliders should be enabled.|
|YES | Menu - Layout: Reset Force Graph Parameters|Select "Reset Force Graph Parameters" | The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked|
|YES | Menu - Layout: Undo Reset|Click "Undo Reset" | The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.|
|YES | Menu - Layout: Link Distance|Input Value | The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph|
|YES | Menu - Layout: Charge|Input Value | The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph|


## GRNsight Function Availability Table

| GRNsight Function | No Graph Loaded | Weighted Graph Loaded | Unweighted Graph Loaded  |
|  ---------------- | --------------- | ----------------------- | ---------------------- |
| Load Graph - None | YES | YES | YES |
| Load Graph - File Menu -> Open | YES | YES | YES |
| Load Graph - File Menu -> Import SIF | YES | YES | YES |
| Load Graph - File Menu -> Import GraphML | YES | YES | YES |
| Load Graph - Demo Menu -> Demo #1 | YES | YES | YES |
| Load Graph - Demo Menu -> Demo #2 | YES | YES | YES |
| Load Graph - Demo Menu -> Demo #3 | YES | YES | YES |
| Load Graph - Demo Menu -> Demo #4 | YES | YES | YES |
| File Menu -> Reload - Select | NO | YES | YES |
| File Menu -> Export Data - Select "To Unweighted SIF" | NO | YES | YES |
| File Menu -> Export Data - Select "To Weighted SIF" | NO | YES | YES |
| File Menu -> Export Data - Select "To Unweighted GraphML" | NO | YES | YES |
| File Menu -> Export Data - Select "To Weighted GraphML" | NO | YES | YES |
| File Menu -> Print - Select | NO | YES | YES |
| Edit Menu -> Preferences - Select "Format edges based on optimized weight parameters" | YES | YES | YES |
| Edit Menu -> Preferences - Select "Default to black edges with regular arrowheads" | YES | YES | YES |
| Format Menu - Check "Lock Force Graph Parameters" | YES | YES | YES |
| Format Menu - Uncheck "Lock Force Graph Parameters" | YES | YES | YES |
| Format Menu - Select "Reset Force Graph Parameters" | YES | YES | YES |
| Format Menu - Click "Undo Reset" | YES | YES | YES |
| Format Menu - Select "Show With Mouse Over" | YES | YES | YES |
| Format Menu - Select "Always Show Edge Weights" | YES | YES | YES |
| Format Menu - Select "Never Show Edge Weights" | YES | YES | YES |
| Help Menu - Select "Getting Started" | YES | YES | YES |
| Help Menu - Select "GRNsight Wiki" | YES | YES | YES |
| Help Menu - Select "About GRNsight" | YES | YES | YES |
| Force Graph Parameter Sliders - Keep at Default Values | YES | YES | YES |
| Force Graph Parameter Sliders - Decrease Link Distance | YES | YES | YES |
| Force Graph Parameter Sliders - Increase Link Distance | YES | YES | YES |
| Force Graph Parameter Sliders - Increase Charge | YES | YES | YES |
| Force Graph Parameter Sliders - Decrease Charge | YES | YES | YES |
| Lock Force Graph Parameters CheckBox - Check | YES | YES | YES |
| Lock Force Graph Parameters CheckBox - Uncheck | YES | YES | YES |
| Reset Force Graph Parameters Button - Click | YES | YES | YES |
| Undo Reset Button - Click | YES | YES | YES |
| Restrict Graph to Viewport - Check | YES | YES | YES |
| Restrict Graph to Viewport - Uncheck | YES | YES | YES |
| Viewport Size - Keep as Detected | YES | YES | YES |
| Viewport Size - Select "Small" | YES | YES | YES |
| Viewport Size - Select "Medium" | YES | YES | YES |
| Viewport Size - Select "Large" | YES | YES | YES |
| Viewport Size - Select "Fit to Window" | YES | YES | YES |
| Hide/Show Edge Weights - Select "Show With Mouse Over" | NO | YES | NO |
| Hide/Show Edge Weights - Select "Always Show Edge Weights" | NO | YES | NO |
| Hide/Show Edge Weights - Select "Never Show Edge Weights" | NO | YES | NO |
| Set Normalization Factor - Enter a Number in the Box and Click "Set Normalization Factor" button | NO | YES | NO |
| Reset Normalization Parameters Button - Click | NO | YES | NO |
| Gray Threshold Slider - Change the Grey Threshold Value | NO | YES | NO |
| D-Pad Control - Click Right Arrow | NO | YES | YES |
| D-Pad Control - Click Left Arrow | NO | YES | YES |
| D-Pad Control - Click Up Arrow | NO | YES | YES |
| D-Pad Control - Click Down Arrow | NO | YES | YES |
| D-Pad Control - Click Center Button | NO | YES | YES |
| Zoom Slider - Increase Zoom Level | NO | YES | YES |
| Zoom Slider - Decrease Zoom Level | NO | YES | YES |
| Node Coloring Menu - Top Dataset - Keep Default Selection | NO | YES | YES |
| Node Coloring Menu - Top Dataset - Select Top Dataset from Dropdown List | NO | YES | YES |
| Node Coloring Menu - Bottom Dataset - Keep Default Selection | NO | YES | YES |
| Node Coloring Menu - Bottom Dataset - Select Bottom Dataset from Dropdown List | NO | YES | YES |
| Node Coloring Menu - Log Fold Change Max Value - Keep Default Value | NO | YES | YES |
| Node Coloring Menu - Log Fold Change Max Value - Increase Log Fold Change Max Value | NO | YES | YES |
| Node Coloring Menu - Log Fold Change Max Value - Decrease Log Fold Change Max Value | NO | YES | YES |
| Node Coloring Menu - Average Replicates Values (Top Dataset) - Check | NO | YES | YES |
| Node Coloring Menu - Average Replicates Values (Top Dataset) - Uncheck | NO | YES | YES |
| Node Coloring Menu - Average Replicates Values (Bottom Dataset) - Check | NO | YES | YES |
| Node Coloring Menu - Average Replicates Values (Bottom Dataset) - Uncheck | NO | YES | YES |
| Node Coloring Menu - Disable Node Coloring Button Toggle - Disable Node Coloring | NO | YES | YES |
| Node Coloring Menu - Disable Node Coloring Button Toggle - Enable Node Coloring | NO | YES | YES |
| DashedLine - NULL | NO | YES | NO |
| DashedLine - Click | NO | YES | NO |
| Grid Layout - NULL | YES | YES | YES |
| Grid Layout - Click Grid Layout Button | YES | YES | YES |
| Grid Layout - Click Force Graph Layout Button | YES | YES | YES |
| Menu - View: Viewport Size - NULL | YES | YES | YES |
| Menu - View: Viewport Size - Click Small | YES | YES | YES |
| Menu - View: Viewport Size - Click Medium | YES | YES | YES |
| Menu - View: Viewport Size - Click Large | YES | YES | YES |
| Menu - View: Viewport Size - Click Fit To Window | YES | YES | YES |
| Menu - View: Restrict Graph to Viewport - NULL | YES | YES | YES |
| Menu - View: Restrict Graph to Viewport - Click | YES | YES | YES |
| Menu - View: Zoom - Input Value | NO | YES | YES |
| Menu - Layout: Graph Options - NULL | NO | YES | YES |
| Menu - Layout: Graph Options - Grid Layout | NO | YES | YES |
| Menu - Layout: Graph Options - Force Graph | NO | YES | YES |
| Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters" | NO | YES | YES |
| Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters" | NO | YES | YES |
| Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters" | YES | YES | YES |
| Menu - Layout: Undo Reset - Click "Undo Reset" | YES | YES | YES |
| Menu - Layout: Link Distance - Input Value | YES | YES | YES |
| Menu - Layout: Charge - Input Value | YES | YES | YES |

## Client Side Tests
### Test 1
Instructions:
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 2
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 3
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 4
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 5
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 6
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 7
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 8
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 9
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 10
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 11
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 12
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 13
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 14
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 15
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 16
Instructions:
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 17
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 18
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 19
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 20
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 21
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 22
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 23
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 24
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 25
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 26
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 27
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 28
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 29
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 30
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 31
Instructions:
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 32
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 33
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 34
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 35
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 36
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 37
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 38
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 39
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 40
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 41
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 42
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 43
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 44
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 45
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 46
Instructions:
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 47
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 48
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 49
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 50
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 51
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 52
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 53
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 54
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 55
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 56
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 57
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 58
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 59
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 60
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 61
Instructions:
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 62
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 63
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 64
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 65
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 66
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 67
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 68
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 69
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 70
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 71
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 72
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 73
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 74
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 75
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 76
Instructions:
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 77
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 78
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 79
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 80
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 81
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 82
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 83
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 84
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 85
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 86
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 87
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 88
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 89
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 90
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Check "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be disabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 91
Instructions:
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 92
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 93
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 94
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 95
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 96
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 97
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 98
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 99
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 100
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 101
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 102
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 103
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 104
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 105
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 106
Instructions:
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 107
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 108
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 109
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 110
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 111
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 112
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 113
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 114
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 115
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 116
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 117
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 118
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 119
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 120
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 121
Instructions:
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 122
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 123
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 124
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 125
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 126
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 127
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 128
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 129
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 130
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 131
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 132
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 133
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 134
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 135
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 136
Instructions:
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 137
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 138
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 139
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 140
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 141
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 142
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 143
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 144
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 145
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 146
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 147
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 148
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 149
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 150
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Grid Layout
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply grid layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 151
Instructions:
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 152
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 153
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 154
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 155
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 156
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 157
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 158
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 159
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 160
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 161
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 162
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 163
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 164
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 165
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 166
Instructions:
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 167
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 168
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 169
Instructions:
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 170
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 171
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Small
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to small viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 172
Instructions:
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 173
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 174
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Medium
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to medium viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 175
Instructions:
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 176
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 177
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Large
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to large viewport size
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 178
Instructions:
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 179
Instructions:
- Grid Layout - Click Grid Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change to grid layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph

### Test 180
Instructions:
- Grid Layout - Click Force Graph Layout Button
- Menu - View: Viewport Size - Click Fit To Window
- Menu - View: Restrict Graph to Viewport - Click
- Menu - View: Zoom - Input Value
- Menu - Layout: Graph Options - Force Graph
- Menu - Layout: Lock Force Graph Parameters - Uncheck "Lock Force Graph Parameters"
- Menu - Layout: Reset Force Graph Parameters - Select "Reset Force Graph Parameters"
- Menu - Layout: Undo Reset - Click "Undo Reset"
- Menu - Layout: Link Distance - Input Value
- Menu - Layout: Charge - Input Value

Results:
- The graph should change back to force graph layout
- The viewport should be set to size that fit to window
- The viewport should restrict graph to viewport
- The viewport should should zoom according to the value
- The graph should apply force graph layout
- The Force Graph Parameter sliders should be enabled.
- The Reset Force Graph Parameters should revert to the default values, if Lock Force Graph Parameters is unchecked
- The Undo Reset should return to the values they had before the Undo Reset button (or menu item) was selected, if the Undo Reset button is enabled.
- The Link Distance should change the link distance value for the slider accordingly and apply it to the force simulation of the graph
- The Charge should change the charge value for the slider accordingly and apply it to the force simulation of the graph


