Updating and Extending GRNsight, a Web Application for Visualizing Gene Regulatory and Protein-Protein Interaction Network Models

Faculty Advisors: John David N. Dionisio, Kam D. Dahlquist

GRNsight is an open-source web application for visualizing models of gene regulatory (GRN) or protein-protein physical interaction networks (PPIs), either uploaded by the user or retrieved from the backend database. GRNsight interoperates with the sister project GRNmap, which performs differential equations modeling of GRNs in MATLAB based on time-course expression data. The GRNmap Excel output workbooks are imported into GRNsight to visualize modeling results with rectangular nodes representing genes and colored edges representing regulatory relationships. GRNsight analyzes the workbooks for proper formatting, and can map between GRNs and PPIs if needed. Warnings and errors are displayed to inform the user of improper structure. Users can create GRNmap input workbooks with data from backend yeast expression and network databases. The backend database has been expanded so that users can filter networks by yeast strain and annotation type. The export interface has also been reorganized, with import and export routines supported by a more extensive test suite for greater robustness and reliability. This enables users without their own data to use the GRNmap model. GRNsight v7.10.0 is available at [https://dondi.github.io/GRNsight/](https://dondi.github.io/GRNsight/).

1285 / 1500 character

(working notes 1)

* GRNsight import and export tests: they do not happen _during_ import/export, but we wrote them as a dev test suite to ensure correct functionality
* Warnings and errors are needed to ensure proper format which in turn ensures correct operation of both GRNsight and GRNmap
* Customization of demos isn't the whole thing: Users can create networks from scratch
* ....creating networks can lead into database filtering by strain and annotation type

(working notes 2)

* Interoperability w/ GRNmap -> data integrity required
* Workflow: information moves to and from GRNmap, thus requiring reliable import/export
* import/export reliability requires good tests and good warnings/errors (Jia, Alex)
* Update to the database will allow users to filter by strain and annotation type (Erika, Carter)
* Also need reliable mapping between genes and proteins (Cindy)

GRNsight is an open-source web application for visualizing models of gene regulatory (GRN) or protein-protein physical interaction networks (PPIs), either uploaded by the user or retrieved from the backend database. The application interoperates with GRNmap, a related but standalone application for simulating these networks.