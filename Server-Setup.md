The production GRNsight server runs multiple processes, each accessed by the main GRNsight website (http://dondi.github.io/GRNsight) in specific contexts. These contexts are:

* _master_: The most recent stable version of GRNsight
* _beta_: The branch of GRNsight on which development is taking place

For each version of GRNsight, two processes are then needed:

* _server_: This is the process that accepts GRNmap spreadsheets and parses them into JSON objects for visualization by GRNsight
* _web-client_: This is the process that delivers the GRNsight user interface

Thus, the GRNsight server runs a total of four processes: _master server_, _master web-client_, _beta server_, and _beta web-client_.

This document describes how the production GRNsight server is set up to run these four processes concurrently.
