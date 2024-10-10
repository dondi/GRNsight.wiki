# Table of Contents
1. [Background](#Background)
2. [Problem](#Problem)
3. [Investigation](#Investigation)
4. [Proposed Solution](#Proposed-Solutions)
5. [Appendix](#Appendix)
# Background
GRNsight includes four primary databases:
1. Expression database
2. Grnsettings database
3. Network database
4. Protein-protein database

This document focuses on the **network database** and **protein-protein database**. Both databases contain:
- A **gene table**
- A **source table**
- A **network table** (referred to as *physical interactions* in the protein-protein database)

Additionally, the protein-protein database includes a **protein table**. All scripts for downloading and uploading data to these databases are located in the `database` folder.

# Problems

1. **Why do we need to migrate?**
   - [YeastMine is no longer supported](https://www.yeastgenome.org/blog/yeastmine-shutting-down-july-15), and we need to transition to AllianceMine. The service link in the sample code is currently non-functional.

2. **What other issues should we address while migrating?**
   1. [#1106](https://github.com/dondi/GRNsight/issues/1106) ERT1 is missing from the network database.

      <img width="556" alt="image" src="https://github.com/user-attachments/assets/b02a8c0a-309a-44de-897d-c828f8f50d12">

        When generating the GRN network, query ERT1 raised an error: "Not found in the database." This issue can also happen to other genes.

   2. [#1053](https://github.com/dondi/GRNsight/issues/1053) Missing expression data for a gene in database cause UI problems
       
       TBD

# Investigation 

## [#1106](https://github.com/dondi/GRNsight/issues/1106) Missing genes in GRN network database

Our short-term solution was to create a union gene table between PPI and GRN, but now we want to investigate further why our query is missing ERT1 and possibly other genes.

The original query approach involved retrieving a list of regulators, followed by querying the targets for each regulator. However, ERT1 was not listed as a regulator in the process. [List of regulators](https://lmu.box.com/s/9fi2ukf84ci7etqw3165plxeuv25a2tn).
When querying the list of regulations from AllianceMine, ~15 connections showed ERT1 as a regulator. [Relevant data in Box](https://lmu.box.com/s/m28hvyx8t0brnl8710pwu9nn9kamj79n).

We would conduct a thorough investigation of the networks, genes, and proteins table to see whether any data is missing. 

### Networks 

#### Server Database vs AllianceMine for GRN
   A comparison between the server network database and the AllianceMine network:

   |                           | Server Database | AllianceMine |
   |---------------------------|-----------------|--------------|
   | **Missing network**        | 2961            | 17           |
   | **Missing regulator genes**| 270             | 1            |
   | **Missing target genes**   | 44              | 6            |

   If you would like more details, please refer to [this link](https://lmu.box.com/s/530m9fteatpz5670a2cq43ci9ohlfmt7).

   _Need to compare PPI_

### Genes

Currently, the gene tables in the server for PPI and GRN are in union. We will compare the [union gene table](https://lmu.box.com/s/wggwyjp0qzzyeup1bbkuv99mqakeougf) with the [AllianceMine gene table](https://lmu.box.com/s/9ez0r38nwqgfa7mxtvyr641rqrcrodq7). 

   |                            | Server Database | AllianceMine |
   |----------------------------|-----------------|--------------|
   | **Total Genes**            | 7016            | 7337         |
   | **Missing genes**          | 321             | 0            |
   | **Empty display name**     | 0               | 1768         |

After investigation, all genes present in the server database are also found in AllianceMine’s gene query. Additionally, AllianceMine includes an extra set of [321 genes](https://lmu.box.com/s/3gyzly2cwxpf05zesk2g599pwe8bm2rk). Among these extra genes, **150** do not have associated display names. Of the **7016 genes** present in the server database, [1639](https://lmu.box.com/s/32hvgl0n050lp5myehaqbnefcwqyq0if) have differing display names in AllianceMine, and within those **1639**, **1618** lack display names entirely.

## [#1053](https://github.com/dondi/GRNsight/issues/1053) Missing expression data for a gene

TBD

# Proposed Solutions

## [#1106](https://github.com/dondi/GRNsight/issues/1106)

**Solution 1: Query the network by requesting the list of regulations in one request.**

The AllianceMine network provides more regulatory connections than the current query. However, it’s unclear whether this is due to differences in data or the fact that YeastMine is down.
   |             **Pros:**     | **Cons:** |
   |---------------------------|-----------------|
   |✅ Query all regulatory networks in one request.                         |❌ Possibly missing some regulators. |
   |✅ Capture more networks than querying regulators individually.          | | 
   |✅ Avoid multiple manual queries if automatic requests are not possible. | | 

**Solution 2: Combine the results of the regulations query and the regulators/targets query. **

First, query the list of regulations. Then, query the list of regulators. For any missing regulators, query their targets.
   
   |             **Pros:**     | **Cons:** |
   |---------------------------|-----------------|
   |✅ Capture all regulatory networks. |❌ Requires many queries if there are a lot of missing regulators.    | 
   |                                    |❌ Automation may not be possible due to AllianceMine's server issues. |

**Solution 3: Modify the gene query, then query the list of regulators **

   |             **Pros:**     | **Cons:** |
   |---------------------------|-----------------|
   |✅ Query all regulatory networks in one request.                         |❌ Possibly missing some regulators. |
   |✅ Query all genes in one request (can be reuse in PPI and GRN and gene expression)           | |
   |✅ Capture more networks than querying regulators individually.          | | 
   |✅ Avoid multiple manual queries if automatic requests are not possible. | | 

Initially, we query genes that have a regulation summary to ensure we are querying all regulators. However, as we discussed, we need to have all the genes, regardless of whether they are regulators or not, in the gene database. Thus, we can modify it by removing the regulation summary constraint. 

   |                           | Server Database | AllianceMine |
   |---------------------------|-----------------|--------------|
   | **Total Genes**           | 7014(GRN+PPI)   | 7743         |


Original query:

<img width="561" alt="image" src="https://github.com/user-attachments/assets/f301456d-94cb-4542-87d1-e646b166223d">

Updated query:

<img width="590" alt="image" src="https://github.com/user-attachments/assets/bfd5757f-f7e9-48d1-8971-f12e3ca47973">


## AllianceMine

**Solution 1:** Manually download data from AllianceMine and process it.

Use the AllianceMine query builder to download data and write a Python script to extract relevant genes and regulators.

   |             **Pros:**     | **Cons:** |
   |---------------------------|-----------------|
   |✅ Simple process, no need for web scraping.                       |❌ Manual download process can be error-prone and time-consuming. |
   |✅ Predictable structure of downloaded file.          | | 
   |✅ API changes won’t affect the process as long as the file format remains the same. | | 

**Solution 2:** Automate data retrieval via web scraping.

Requires further investigation on how to automate downloading of entire tables from AllianceMine.
   |             **Pros:**     | **Cons:** |
   |---------------------------|-----------------|
   |✅ Prevents manual errors. |❌ Can break if the website structure changes. |
   | | ❌ May violate the website’s terms of service (check AllianceMine policies).| 
   | |❌ Requires ongoing maintenance to ensure functionality. | 

# Appendix

- **GRN Network AllianceMine Query Builder**
<img width="389" alt="image" src="https://github.com/user-attachments/assets/44967a6d-55ab-4ebf-99f7-1df4d54f0b69">

- **Regulators Query**
<img width="419" alt="image" src="https://github.com/user-attachments/assets/543d9d03-3944-4cc7-aa02-f11b620d9e77">
