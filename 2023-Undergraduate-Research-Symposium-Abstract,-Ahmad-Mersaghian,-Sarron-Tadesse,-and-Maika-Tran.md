Improved Functionality of GRNsight: a Web Application for Visualizing Gene Network Models

Ahmad R. Mersaghian, Sarron A. Tadesse, Maika Tran, John David N. Dionisio, Kam D. Dahlquist

Department of Computer Science, Department of Biology, Loyola Marymount University, 1 LMU Drive, Los Angeles, CA 90045 USA

GRNsight is an open-source web application and service for visualizing 
models of gene regulatory networks (GRNs). A gene regulatory network 
consists of genes, transcription factors, and the regulatory connections 
between them which govern the level of expression of mRNA and protein 
from genes. GRNmap is a MATLAB program that performs parameter 
estimation and forward simulation of a differential equations model of a GRN 
based on user-provided expression data. GRNsight reads Microsoft Excel 
input and output workbooks from GRNmap and automatically displays the 
model data as a graph. Graph edges are color-coded based on the activation 
and repression relationships between the transcription factors, and nodes 
are color-coded with time course gene expression data provided by the user 
or retrieved from the backend database. The recently added dataset 
(Apweiler et al. (2012)) was integrated into the menu options for user 
availability. The information for generated network calls is now obtained 
from Saccharomyces Genome Database (SGD) via the Yeastmine website. In 
addition, the documentation for loading a local copy of GRNsight's databases
was completed which allows for further testing of new developments and 
functionality. To develop better coding practices the Abstract Programming 
Interface (API) module as well as GRNsight Data Access Layer (DAL) were 
refactored and expanded to reduce the amount of hard-coded database 
information. In parallel, the ongoing development of GRNsight is focused on 
fixing bugs and adding enhancements to the user interface and graph layout.
GRNsight is freely available at http://dondi.github.io/GRNsight/.