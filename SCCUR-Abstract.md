[SCCUR abstract submission guidelines](http://apps.fullerton.edu/sccur_csuf/guidelines/submission.htm)

**Improvements to GRNsight: a Web Application for Visualizing Models of Gene Regulatory Networks**

Nicole Anguiano, Anindita Varshneya <br>
Dr. John David N. Dionisio, Dr. Kam D. Dahlquist, Dr. Ben G. Fitzpatrick

A gene regulatory network (GRN) consists of genes, transcription factors, and the regulatory connections between them which govern the level of expression of mRNA and protein from genes. GRNs can be mathematically modeled by applications such as GRNmap, a MATLAB program that performs parameter estimation and forward simulation of a differential equations model of a GRN. Computer representations of GRNs, such as the models output by GRNmap, are typically in the form of tabular spreadsheets that are not easily interpretable. To address this need, we developed GRNsight to display GRNs as diagrams visualizing the regulatory relationships between each gene in the network.

GRNsight is an open source web application for visualizing mathematical models of GRNs. It is written in JavaScript, with diagrams facilitated by D3.js, a data visualization library. Node.js and the Express framework handle server-side functions.

GRNsight automatically creates and displays diagrams of GRN models from uploaded GRNmap spreadsheets. Demo spreadsheets are available for users who do not have their own models. GRNsight’s diagrams are based on D3.js’s force graph layout algorithm, which was then customized to support the specific needs of GRN visualization. GRNsight colors edges by sign (activation or repression), adjusts thickness based on magnitude ranges, and uses bezeled arrowheads and line segments for activation and repression, respectively. Visualizations are customizable through manual node dragging and sliders that adjust D3.js’s force layout parameters. Since version one, GRNsight has acquired significant user interface improvements, bug fixes, extended robustness, and aesthetic refinements, particularly for edge markers. GRNsight is currently on version 1.6, with beta version 1.7 available for testing new features. 
