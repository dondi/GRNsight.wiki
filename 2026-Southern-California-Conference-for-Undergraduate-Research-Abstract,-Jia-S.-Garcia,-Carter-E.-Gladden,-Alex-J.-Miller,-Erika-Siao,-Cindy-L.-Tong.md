Updating and Extending GRNsight, a Web Application for Visualizing Gene Regulatory and Protein-Protein Interaction Network Models

Faculty Advisors: John David N. Dionisio, Kam D. Dahlquist

GRNsight is an open-source web application for visualizing models of gene regulatory (GRN) or protein-protein physical interaction networks (PPIs), either uploaded by the user or retrieved from the backend database. GRNsight interoperates with the sister project GRNmap for modeling GRNs and PPIs. The GRNmap “workbooks” are input into GRNsight to visualize and model their networks. GRNsight analyzes the workbooks for proper formatting while importing through extensive tests. Warnings and errors are displayed to inform the user of improper structure. Users can customize built-in demos to export user data to Microsoft Excel. The backend database has been expanded so that users can filter networks by yeast strain and annotation type. Users are able to right-click a node representing a gene or protein to access additional information. Maintaining reliable access to this data supports accurate and current biological information within GRNsight, that connection has been expanded to allow more data for different yeast strains. GRNsight provides accurate visualization of molecular interaction models, supporting effective data interpretation and biological discovery. GRNsight Classic v7.10.0 is available at[ https://dondi.github.io/GRNsight/](https://dondi.github.io/GRNsight/).

1390 / 1500 character

(working notes)

* Interoperability w/ GRNmap -> data integrity required
* Workflow: information moves to and from GRNmap, thus requiring reliable import/export
* import/export reliability requires good tests and good warnings/errors (Jia, Alex)
* Update to the database will allow users to filter by strain and annotation type (Erika, Carter)
* Also need reliable mapping between genes and proteins (Cindy)

GRNsight is an open-source web application for visualizing models of gene regulatory (GRN) or protein-protein physical interaction networks (PPIs), either uploaded by the user or retrieved from the backend database. The application interoperates with GRNmap, a related but standalone application for simulating these networks.