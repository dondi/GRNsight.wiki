### 1.1 Server Subsystem
      1.1.1. The subsystem shall receive xlsx files from the web client.
      1.1.2. The subsystem shall parse the xlsx file into a JSON object.
      1.1.3. The subsystem shall validate the JSON object.
      1.1.4. The subsystem shall send an error to the web client if validation fails.
      1.1.5. The subsystem shall POST the JSON object to the web client if validation succeeds.
      1.1.6. The subsystem should receive JSON objects from the web client.
      1.1.7. The subsystem should convert the JSON object into an xslx document.
      1.1.8. The subsystem should POST the xlsx document to the web client.

### 1.2 Web Client Subsystem
      1.2.1. The subsystem shall consist of three web pages 
      1.2.2. The first page shall be an instructional page
      1.2.3. The second page shall be the upload page
        1.2.3.1. The page shall accept an xlsx file.
        1.2.3.2. The page shall validate the input file.
        1.2.3.3. The page shall display an error if the validation fails.
        1.2.3.4. The page shall POST the input file to the server if the validation succeeds.
      1.2.4. The Third page shall be the visualization page.
        1.2.4.1. The page shall GET the parsed file from the server.
        1.2.4.2. The page shall run the visualizer on the parsed data.
        1.2.4.3. The page shall display the visualization.
        1.2.4.4. The page should allow users to manipulate the visualization.
        1.2.4.5. The page should allow users to submit the changes.
          1.2.4.5.1. The page should convert the changed graph into a JSON object.
          1.2.4.5.2. The page should POST the JSON to the server.
          1.2.4.5.3. The page should GET an xlsx document from the server.
          1.2.4.5.4. The page should prompt user to download the xlsx document.

### 1.3 Visualizer Subsystem
      1.3.1. The subsystem shall run on the web client application.
      1.3.2. The subsystem shall use D3 to create a force-directed graph.
        1.3.2.1. The subsystem shall read data from a JSON object provided by the web client
        1.3.2.2. The subsystem shall create nodes to represent genes
          1.3.2.2.1. The subsystem shall label each node with the gene's scientific name.
        1.3.2.3. The subsystem shall create lines between nodes to represent a gene regulating another gene.
        1.3.2.4. The subsystem shall color the lines to represent positive and negative influence.
          1.3.2.5. Red lines shall signify a negative influence.
          1.3.2.6. Blue lines shall signify a positive influence.
    

