**GRNsight: a Web Application for Visualizing Models of Gene Regulatory Networks**

Britain Southwick, Nicole Anguiano  
Dr. John David N. Dionisio, Dr. Kam D. Dahlquist, Dr. Ben G. Fitzpatrick

A gene regulatory network (GRN) consists of genes, transcription factors, and the regulatory connections between them, which govern the level of expression of mRNA and protein from those genes. GRNs can be mathematically modeled and simulated by applications such as GRNmap, a Matlab program that estimates the parameters and performs forward simulations of a differential equations model of a GRN. Computer representations of GRNs, such as the models output by GRNmap, are tabular spreadsheets that are not easily read by people.  Ideally, GRNs should be displayed as diagrams (graphs) detailing the regulatory relationships (edges) between each gene (node) in the network. To address this need, we developed GRNsight.

GRNsight is an open source web application for visualizing mathematical models of GRNs. It allows users to upload spreadsheets generated GRNmap and uses the information in these spreadsheets to automatically create and display a graph of the GRN model. The application colors the edges and adjusts their thickness based on the sign (activation or repression) and the strength (magnitude) of the regulatory relationship, respectively.  Finally, GRNsight then allows the user to modify the graph in order to define the best visual layout for the network. Most of GRNsight is written in Javascript. HTTP requests are handled using Node.js and the Express framework. Graphs are generated through D3.js, a Javascript data visualization library.

Useful reference on modeling gene regulatory networks:  http://www.cs.ucdavis.edu/~filkov/papers/chapter.pdf