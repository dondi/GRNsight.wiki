[SCCUR abstract submission guidelines](http://apps.fullerton.edu/sccur_csuf/guidelines/submission.htm)

This text was taken directly from the [abstract page](https://github.com/dondi/GRNsight/wiki/Abstract), with some edits

**Improvements to GRNsight: a Web Application for Visualizing Models of Gene Regulatory Networks**

Nicole Anguiano, Anindita Varshneya <br>
Dr. John David N. Dionisio, Dr. Kam D. Dahlquist, Dr. Ben G. Fitzpatrick

A gene regulatory network (GRN) consists of genes, transcription factors, and the regulatory connections between them. GRNs can be mathematically modeled and simulated by applications such as GRNmap, a MATLAB program that performs forward simulations of a GRN differential equations model. Computer representations of GRNs such as GRNmap’s output typically take the form of spreadsheets that are not easily interpretable. GRNsight was developed to address this need; it is an open source web application for visualizing GRNs as diagrams where genes are nodes and regulatory relationships are edges connecting them.

Users upload GRNmap-generated spreadsheets into GRNsight to automatically create and display a diagram of the GRN model. Demo spreadsheets are available for users who do not have their own models. GRNsight colors edges based on their sign (activation or repression) and adjusts their thickness based on ranges of activation/repression magnitude. Activation is represented with an arrowhead and repression with a line segment. Visualizations are customizable through manual node dragging and sliders that adjust automated layout parameters. Since version one, GRNsight has acquired significant user interface improvements, as well as bug fixes, extended robustness, and aesthetic refinements, particularly for edge markers. GRNsight is written in JavaScript, with graphs facilitated by D3.js, a data visualization library. Node.js and the Express framework handle server-side functions. GRNsight is currently on version 1.6, with a beta version 1.7 available for testing of new features. 