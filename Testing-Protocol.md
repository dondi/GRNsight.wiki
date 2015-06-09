> Work in progress: This page will evolve into *manual* testing protocol only.
> Start the page with instructions for running automated tests with Mocha.
> The rest of the page should be whittled down to tests that must be conducted
> by a human (e.g., something that requires browser interaction).

Here is a preliminary testing protocol. The state diagram for the locking/unlocking/resetting of the sliders is at the bottom.

1. Upload a file of an incorrect file type. It should return an error.  File types to try include .accdb, .ai, .bmp, .css, .csv, .doc, .docx, .eps, .gif, .gz, .htm, .jar, .jpg, .mdb, .msi, .ods, .pdf, .png, .ppt, .pptx, .py, .rtf, .tar, .tif, .txt, .xml, .zip.
2. Upload an xls file. It should return an error.
3. Upload an xlsx input file. It should display correctly, with black lines.

4. Move the Link Distance slider to the maximum. It should display "500" and the lines between the nodes should become very long. 
5. Click "Reset Sliders". Link Distance should go back to 200. 
6. Move the Charge slider to the maximum. It should display "0", and the nodes should cluster close together in the center. 
7. Click "Reset Sliders". Charge should go back to -500.
8. Move the Charge Distance to the minimum. It should display "0" and the nodes should cluster close together in the center. 
9. Click "Reset Sliders". Charge Distance should go back to 1000.
10. Move the Gravity Slider to the maximum. It should display "1" and the nodes should cluster close together in the center. 
11. Click "Reset Sliders". Gravity should go back to 0.1. 
12. Check the "Lock Force Graph Parameters" checkbox. Attempt to move each of the sliders. It should not allow you to.  
13. Drag around several of the nodes. They should lock in place upon letting go of them.
14. Uncheck the "Lock Force Graph Parameters" checkbox. Move the Link Distance, Charge, and Gravity sliders to maximum, and the Charge Distance slider to minimum. Ensure that the locked nodes do not move with the changing sliders.
15. Double-click one of the locked nodes. It should become affected by the sliders. (Note: This is known to not work correctly the vast majority of the time. Generally, I just continue double-clicking the same node until it unlocks).
16. Reload the page. Ensure that the sliders return to their default positions with their default values. 
17. Upload an xlsx output file. It should display correctly, with colored and weighted lines.
18. Repeat steps 4-16 with the output file. 
20. Hover over one of the lines. It should display the value in a tooltip. 
21. Submit 10 different random files (input and output) without reloading the page. Each should display properly without error. 
22. Reload the page. Load a weighted GRN. It should appear with colored lines and both arrowheads and repressor bars.
23. Go to Edit > Preferences and select "Default to black edges with regular arrowheads". Ensure that a check appears next to this option.
24. Reload the weighted GRN via the File > Reload button. The GRN should load with black lines and regular arrowheads.
25. Load an unweighted GRN. It should appear as normal. 
26. Go to Edit > Preferences and select "Format edges based on optimized weight parameters". Ensure that a check appears next to this option.
27. Reload the unweighted GRN. Its appearance should be as it was before.
28. Load a weighted GRN. It should appear with colored lines and both arrowheads and repressor bars.

GRNsight State Diagram for the Locking, Unlocking, and Resetting of Nodes

![](https://github.com/dondi/GRNsight/blob/beta/documents/GRNsight%20State%20Diagram.png)


Test Files and Expected Outcomes:

Folder Name|File Name|Modifications Made
----|----|----
adjacency-matrix-modifications|asymmetric-gene-order-input.xlsx|Copy and pasted (transposed) the target genes to source genes in the network sheet only. Switched the position of several source genes in the network sheet only.
adjacency-matrix-modifications|asymmetric-gene-order-output.xlsx|Copy and pasted (transposed) the target genes to source genes in both sheets. Switched the position of several source genes in both sheets.
adjacency-matrix-modifications|empty-column-input.xlsx|Deleted all data in column G in the network sheet.
adjacency-matrix-modifications|empty-column-output.xlsx|Deleted all data in column G in both sheets.
adjacency-matrix-modifications|empty-row-input.xlsx|Deleted all data in row in the network sheet.
adjacency-matrix-modifications|empty-row-output.xlsx|Deleted all data in row in both sheets.
adjacency-matrix-modifications|extra-data-random-cell-both-output.xlsx|0 in R31 (outside of the matrix) in both sheets.
adjacency-matrix-modifications|extra-data-random-cell-network-only-input.xlsx|0 in R31 (outside of the matrix) in network sheet only.
adjacency-matrix-modifications|extra-data-random-cell-network-only-output.xlsx|0 in R31 and L29 (outside of the matrix) in network sheet only.
adjacency-matrix-modifications|extra-data-random-cell-network-optimized-only-output.xlsx|0 in Q31 (outside of the matrix) in network optimized weights sheet only.
adjacency-matrix-modifications|missing-value-both-sheets-output.xlsx|Missing value in C4 in both sheets.
adjacency-matrix-modifications|missing-value-network-only-input.xlsx|Missing value in C4 in network sheet only.
adjacency-matrix-modifications|missing-value-network-only-output.xlsx|Missing value in C4 in network sheet only.
adjacency-matrix-modifications|missing-value-network-optimized-only-output.xlsx|Missing value in C4 in network optimized weights sheet only.
adjacency-matrix-modifications|text-data-type-inside_related-both-output.xlsx|Changed data type in B7 from General to Text in both sheets.
adjacency-matrix-modifications|text-data-type-inside_related-net-only-input.xlsx|Changed data type in B7 from General to Text in network sheet only.