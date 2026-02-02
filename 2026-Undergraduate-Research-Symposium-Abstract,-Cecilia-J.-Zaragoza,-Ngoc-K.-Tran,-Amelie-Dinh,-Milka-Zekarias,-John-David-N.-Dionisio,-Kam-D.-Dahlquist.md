A Modernized Framework for GRNsight, a Web Application for Visualizing Gene Regulatory and Protein-Protein Interaction Network Models

Cecilia J. Zaragoza, Ngoc K. Tran, Amelie Dinh, Milka Zekarias, John David N. Dionisio, Kam D. Dahlquist

Department of Computer Science, Department of Biology, Loyola Marymount University, 1 LMU Drive, Los Angeles, CA 90045, USA

GRNsight is an open-source web application for visualizing models of gene regulatory networks (GRNs) and protein-protein physical interaction networks (PPIs). A gene regulatory network consists of genes, transcription factors, and the regulatory connections between them, which govern the expression level of mRNA and protein from genes. As its core, GRNsight integrates a PostgreSQL backend, where yeast data from AllianceMine is stored. With graph models, rectangular nodes represent genes or proteins and have edges connecting them. While GRNs have directed edges to indicate regulatory relationships, with edge thickness indicating regulation strength, PPIs have undirected edges to indicate physical binding. GRNsight is now positioned to comprehensively address GRNs and PPIs, offering a unified platform for visualizing diverse molecular interaction models and enabling biologists to have new insights. 

GRNsight has been migrated from Vanilla JavaScript to a React Vite front-end with Grommet UI styling to increase future code maintainability. Improved state management across the web application and the separation of code into reusable components result in increased code maintainability. Bernstein basis polynomials are used to display the arrowheads of the Bezier curve edges to the perimeter of the node. Vite and Vitetest have been integrated for automated builds, unit tests, and linting to streamline development processes. By combining a durable data backend with a modernized, responsive frontend, GRNsight provides a performant and maintainable framework that allows biologists to gain deeper insights into complex molecular systems. GRNsight React is available at [https://dondi.github.io/GRNsight/react-thesis-4081](https://dondi.github.io/GRNsight/react-thesis-4081).

Word Count: 249
