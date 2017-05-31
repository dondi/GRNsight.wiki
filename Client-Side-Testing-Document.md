Test document [here](https://github.com/dondi/GRNsight/wiki/test---Client-Side-Testing-Document)
Legend:
* "Status" means whether that option is being used in the test procedure.

| GRNsight Option | Status |  Action | Result | 
| --------------- | ------ | ------- | ------ | 
|File Menu -> Print|DISABLED | Select | GRNsight should open the Print Dialogue Box, if there is a graph loaded|
|File -> Export Data|DISABLED | Select "To Unweighted SIF" | GRNsight should export an unweighted SIF file from the graph currently loaded, if there is a graph loaded|
|File -> Export Data|DISABLED | Select "To Weighted SIF" | GRNsight should export an weighted SIF file from the graph currently loaded, if there is a graph loaded|
|File -> Export Data|DISABLED | Select "To Unweighted GraphML" | GRNsight should export an unweighted GraphML file from the graph currently loaded, if there is a graph loaded|
|File -> Export Data|DISABLED | Select "To Weighted GraphML" | GRNsight should export an weighted GraphML file from the graph currently loaded, if there is a graph loaded|
|File - Reload|DISABLED | Click | The graph should center, zoom to 100%, and reapply the force graph parameters, if there is a graph loaded|
|Side Bar - Hide/Show Edge Weights|DISABLED | Show With Mouse Over | The edge weight should display when user mouses over an edge.|
|Side Bar - Hide/Show Edge Weights|DISABLED | Always Show Edge Weights | The edge weight should always be visible.|
|Side Bar - Hide/Show Edge Weights|DISABLED | Never Show Edge Weights | The edge weight should not be displayed.|
|Viewport Size|DISABLED | Detected | The viewport size should be automatically detected and set to small, medium, or large, based on the browser window.|
|Viewport Size|DISABLED | Small | The viewport size should be set to small, unless this was the size automatically detected.|
|Viewport Size|DISABLED | Medium | The viewport size should be set to medium, unless this was the size automatically detected.|
|Viewport Size|DISABLED | Large | The viewport size should be set to large, unless this was the size automatically detected.|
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
|Load Graph|DISABLED | None | GRNsight should have no graph in the viewport|
|Load Graph|DISABLED | File Menu -> Open | GRNsight should generate a network graph from the Excel workbook given no warnings or errors are generated.|
|Load Graph|DISABLED | File Menu -> Import SIF... | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|Load Graph|DISABLED | File Menu -> Import GraphML... | GRNsight should generate a network graph from the SIF file given no warnings or errors are generated.|
|D-Pad Control|DISABLED | Click Right Arrow | The graph should  if there is a graph loaded|
|D-Pad Control|DISABLED | Click Left Arrow | The graph should  if there is a graph loaded|
|D-Pad Control|DISABLED | Click Up Arrow | The graph should  if there is a graph loaded|
|D-Pad Control|DISABLED | Click Down Arrow | The graph should  if there is a graph loaded|
|D-Pad Control|DISABLED | Click Center Button | The graph should  if there is a graph loaded|
|Zoom Slider|DISABLED | Increase Zoom Level | The graph should  if there is a graph loaded|
|Zoom Slider|DISABLED | Decrease Zoom Level | The graph should  if there is a graph loaded|
|Edit Menu -> Preferences|DISABLED | Select "Format edges based on optimized weight parameters" | GRNsight should format edges based on optimized weight parameters when a graph is loaded|
|Edit Menu -> Preferences|DISABLED | Select "Default to black edges with regular arrowheads" | GRNsight should default to black edges with regular arrowheads when a graph is loaded|