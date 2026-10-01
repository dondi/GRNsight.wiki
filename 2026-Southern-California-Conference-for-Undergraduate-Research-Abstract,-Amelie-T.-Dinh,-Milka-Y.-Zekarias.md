## Original Abstract

Refactoring the Gene Page Feature and React Framework for GRNsight 7.10, a Web Application for Visualizing Gene Regulatory and Protein-Protein Interaction Network Models

Amelie T. Dinh, Milka Y. Zekarias

Faculty Advisors: John David N. Dionisio, Kam D. Dahlquist

GRNsight is an open-source web application for visualizing models of small-scale gene regulatory (GRN) or protein-protein physical interaction networks (PPIs), either uploaded by the user or retrieved from the backend yeast database. Genes or proteins are represented as rectangular nodes with arrows (GRN) or lines (PPI) connecting them, automatically laid out in a graph. When a user right-clicks on a node, a gene page opens in a new window to provide information about the gene from public databases that GRNsight accesses via API calls. GRNsight's API integrations had to be updated due to changes in the external databases: UniProt, JASPAR, and the Saccharomyces Genome Database. We have also migrated the GRNsight code from a Pug/jQuery/Bootstrap framework (GRNsight Classic) to a modernized React/Grommet framework (GRNsight React). So far, many of Classic’s features are live on GRNsight React, including the main visual interface, loading demo graphs, loading a network from user-uploaded files or the backend database, automated graph layout using D3.js's force graph alorithm, and user controls like zooming and scrolling. GRNsight provides accurate visualization of molecular interaction models, supporting effective data interpretation and biological discovery. GRNsight Classic v7.10.0 is available at https://dondi.github.io/GRNsight/ and GRNsight React is available at https://dondi.github.io/GRNsight/react-thesis-4081/. 

Currently 1438/1500 characters/198 words