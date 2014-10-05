[SCCUR abstract submission guidelines](http://apps.fullerton.edu/sccur_csuf/guidelines/submission.htm)

This text was taken directly from the [abstract page](https://github.com/dondi/GRNsight/wiki/Abstract), with some edits

**Improvements to GRNsight: a Web Application for Visualizing Models of Gene Regulatory Networks**

Nicole Anguiano, Anindita Varshneya <br>
Dr. John David N. Dionisio, Dr. Kam D. Dahlquist, Dr. Ben G. Fitzpatrick

Gene regulatory networks (GRNs) consist of genes, transcription factors, and their regulatory connections. GRNs can be mathematically modeled by applications such as GRNmap, a MATLAB program that performs forward simulations of GRN differential equations models. Computer representations of GRNs, like GRNmap’s output, are typically spreadsheets that are not easily interpretable. GRNsight was developed to address this; it is an open source web application for visualizing GRNs as diagrams where the genes are represented by nodes and regulatory relationships are the edges connecting them.

GRNsight automatically creates and displays diagrams of GRN models from uploaded GRNmap spreadsheets. Demo spreadsheets are available for users without their own models. GRNsight colors edges by sign (activation or repression), adjusts thickness based on magnitude ranges, and uses arrowheads and line segments for activation and repression, respectively. Visualizations are customizable through manual node dragging and adjustable automated layout parameters. Since version one, GRNsight has acquired significant user interface improvements, bug fixes, extended robustness, and aesthetic refinements, particularly for edge markers. GRNsight is written in JavaScript, with graphs facilitated by D3.js, a data visualization library. Node.js and the Express framework handle server-side functions. GRNsight is currently on version 1.6, with beta version 1.7 available for testing new features. 