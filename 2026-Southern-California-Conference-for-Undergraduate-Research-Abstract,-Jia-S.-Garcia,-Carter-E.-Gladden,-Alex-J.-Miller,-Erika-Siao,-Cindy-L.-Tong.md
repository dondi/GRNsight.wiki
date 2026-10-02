Updating and Extending GRNsight, a Web Application for Visualizing Gene Regulatory and Protein-Protein Interaction Network Models

Faculty Advisors: John David N. Dionisio, Kam D. Dahlquist

GRNsight is an open-source web application for visualizing models of gene regulatory (GRN) or protein-protein physical interaction networks (PPIs), either uploaded by the user or retrieved from the backend database. A gene regulatory network consists of genes, transcription factors, and the regulatory connections between them that govern mRNA and protein expression levels. PPIs represent binding between proteins. Users are able to right-click on a node representing a gene or protein to access additional biological information. For protein nodes, the correct gene information is now retrieved, and the naming logic was consolidated for organization. The current gene information page has been updated to replace deprecated API integrations that no longer function, and the retrieval of biological information from external databases has been restored. Users can export user-uploaded data and demos to Microsoft Excel through a checkbox selection modal to customize the sheet. Maintaining reliable access to this data supports accurate and current biological information within GRNsight, that connection has been expanded to allow more data for different yeast strains. GRNsight provides accurate visualization of molecular interaction models, supporting effective data interpretation and biological discovery. GRNsight Classic v7.10.0 is available at[ https://dondi.github.io/GRNsight/](https://dondi.github.io/GRNsight/).

1390 / 1500 character

(working notes)

* Interoperability w/ GRNmap -> data integrity required
* Workflow: information moves to and from GRNmap, thus requiring reliable import/export
* import/export reliability requires good tests and good warnings/errors (Jia, Alex)
* Update to the database will allow users to filter by strain and annotation type (Erika, Carter)
* Also need reliable mapping between genes and proteins (Cindy)

GRNsight is an open-source web application for visualizing models of gene regulatory (GRN) or protein-protein physical interaction networks (PPIs), either uploaded by the user or retrieved from the backend database. The application interoperates with GRNmap, a related but standalone application for simulating these networks.