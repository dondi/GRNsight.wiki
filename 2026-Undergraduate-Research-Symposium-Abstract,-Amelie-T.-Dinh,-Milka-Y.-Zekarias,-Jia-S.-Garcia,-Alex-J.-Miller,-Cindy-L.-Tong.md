Data Modeling and Exportation for GRNsight 7.2, a Web Application for Visualizing Gene Regulatory and Protein-Protein Interaction Network Models

Amelie T. Dinh, Milka Y. Zekarias, Jia S. Garcia, Alex J. Miller, Cindy L. Tong

Department of Computer Science, Department of Biology, Loyola Marymount University, 1 LMU Drive, Los Angeles, CA 90045, USA

GRNsight is an open-source web application for visualizing models of gene regulatory networks (GRNs). A gene regulatory network consists of genes, transcription factors, and the regulatory connections between them that govern mRNA and protein expression levels. GRNsight also supports visualization of protein–protein physical interaction (PPI) networks. While GRNs are represented with directed edges, PPI networks use undirected edges to indicate protein binding interactions.
Recent development has focused on deeper integration of PPI networks. Node coloring for PPIs is disabled by default but can be enabled by users, who may choose to apply expression data from either top or bottom expression datasets. Node coloring for unweighted GRNs and PPIs has undergone multiple rounds of debugging to ensure a correct default off state while still allowing users to enable the feature and retrieve expression data from the GRNsight expression database.
GRNsight reads user-uploaded Microsoft Excel workbooks and automatically generates an interactive graph. Users without their own data may instead select a GRN or PPI from GRNsight’s back-end PostgreSQL database, which includes updated 2026 yeast datasets sourced from AllianceMine.
Export functionality has also been enhanced to display a preselected expression data source origin and to allow users to either choose an expression data source or export data without any expression data.
Continuous development prioritizes bug fixes, user interface improvements, and expanded documentation. With enhanced node coloring and export functionality that improve the clarity and accessibility of network data, GRNsight provides accurate visualization of molecular interaction models, supporting effective data interpretation and biological discovery.

Word Count: 250

