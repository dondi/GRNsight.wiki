Visualization and Testing Improvements for GRNsight: a web application for visualizing models of gene regulatory networks

GRNsight is a web application and service for visualizing small- to medium-scale gene regulatory networks (GRNs). A GRN consists of genes, transcription factors, and the regulatory connections between them which govern the level of expression of mRNA and protein from genes. GRNsight produces weighted or unweighted network graphs by representing genes as nodes and regulatory connections as edges, with colors, end markers, and thicknesses corresponding to the sign and magnitude of activation or repression. Visualizations can be modified through manual node dragging and sliders that adjust the force graph parameters. New features have been developed to lay the groundwork towards extending the visualization capabilities of GRNsight. The Excel spreadsheet importer has been redesigned to read and store data from the entire Excel output produced by GRNmap, a MATLAB GRN modeling program, allowing temporal gene expression data and the results of the GRNmap forward simulation to be available for visualization. Additionally, GRNsight's underlying force simulation has been updated to be consistent with the latest features of d3.js, a JavaScript visualization library. Using the extended capabilities of the importer and the latest d3.js visualization library, future work includes developing a framework to visualize the gene expression over time, through coloring the nodes in the network graph. The node coloring feature provides a more complete visual representation of the GRN, allowing GRNsight users to better derive insights from the data that model these networks. New testing features include a comprehensive SIF syntactic test suite, and an automatic client-side test generator, which produces a document that can be followed by a user to systematically test specific combinations of user interface functions. GRNsight follows open and test-driven development best practices, where a testing framework consisting of over 160 automated unit tests ensures that the program is running as expected. The GRNsight application http://dondi.github.io/GRNsight/ and code https://github.com/dondi/GRNsight are available under the open source BSD license.

(309 words)

Keywords: Scientific Visualization, Software Engineering

NOTES:

Completed 
- SIF Syntactic testing
- Devops Improvements (CI, Automated Code Coverage)
- Viewport size and zoom slider fixes
- Automated Client Side Testing Document generation

In Progress
- D3 port to v4
- Update underlying force simulation library to be consistent with the latest features in d3.js. 
- Generalized data structure for Excel Import

Future
- Node Coloring