## Original Abstract

Gene Page and React Refactorization for GRNsight 7.4, a Web Application for Visualizing Gene Regulatory and Protein-Protein Interaction Network Models

Amelie T. Dinh, Milka Y. Zekarias, Jia S. Garcia, Carter Gladden, Alex J. Miller, Erika Siao, Cindy L. Tong

Faculty Advisors: John David N. Dionisio, Kam D. Dahlquist

GRNsight is an open-source web application for visualizing models of gene regulatory (GRN) or protein-protein physical interaction networks (PPIs), either uploaded by the user or retrieved from the backend database. A gene regulatory network consists of genes, transcription factors, and the regulatory connections between them that govern mRNA and protein expression levels. PPIs represent binding between proteins. Users are able to right-click on a node representing a gene or PPI to access additional biological information. The current gene information page is being updated to replace deprecated API integrations that no longer function and restore the retrieval of biological information from external databases. Maintaining reliable access to this data supports accurate and current biological information within GRNsight. Also underway is a migration effort to a modernized React framework, transcribing code logic behind these major features from GRNsight Classic. Many of Classic’s offerings are live on GRNsight React, from demo graphs to much of the visual user interface. File structure has begun to see a refactoring with builds referencing specific file names (file.beta vs file.production). Functionality updates continue, aiming to catch up to and surpass Classic. GRNsight provides accurate visualization of molecular interaction models, supporting effective data interpretation and biological discovery. GRNsight Classic v7.4.0 is available at https://dondi.github.io/GRNsight/.

Currently 1498 characters/214 words
