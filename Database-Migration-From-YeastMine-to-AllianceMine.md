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
   - [YeastMine is no longer supported](https://www.yeastgenome.org/blog/yeastmine-shutting-down-july-15), and we need to transition to AllianceMine.

2. **What other issues should we address while migrating?**
   1. [#1106](https://github.com/dondi/GRNsight/issues/1106) ERT1 is missing from the network database.

      <img width="556" alt="image" src="https://github.com/user-attachments/assets/b02a8c0a-309a-44de-897d-c828f8f50d12">

        When generating the GRN network, query ERT1 raised an error message: "Not found in the database." This issue can also affect other genes.

# Investigation 

## [#1106](https://github.com/dondi/GRNsight/issues/1106) Missing genes in GRN network database

Our short-term solution was to create a union gene table between PPI and GRN, but now we want to investigate further why our query is missing ERT1 and possibly other genes.

The original query approach involved retrieving a list of regulators, followed by querying the targets for each regulator. However, ERT1 was not listed as a regulator in the process. [List of regulators](https://lmu.box.com/s/9fi2ukf84ci7etqw3165plxeuv25a2tn).
When querying the list of regulations from AllianceMine, ~15 connections showed ERT1 as a regulator. [Relevant data in Box](https://lmu.box.com/s/m28hvyx8t0brnl8710pwu9nn9kamj79n).

We would thoroughly investigate the networks, genes, and proteins table to see whether any data is missing. 

### Networks 

#### Server Database vs AllianceMine for GRN
   A comparison between the server network database and the AllianceMine network:

   
![networks](https://github.com/user-attachments/assets/fba6b26d-f6d0-420c-96ea-1b7aaacaf45b)
![regulators](https://github.com/user-attachments/assets/b55ba75f-1a6a-4d7c-862b-46093635c5fe)
![target genes](https://github.com/user-attachments/assets/0c479eec-162a-46c9-8b32-80c41ba24e2d)

   If you would like more details, please refer to [this link](https://lmu.box.com/s/530m9fteatpz5670a2cq43ci9ohlfmt7).

### Genes

AllianceMine provides [a list of all yeast genes](https://www.alliancegenome.org/bluegenes/alliancemine/results/ALL_Yeast_Genes), which is already given without the need to build the query builder from scratch. However, when I created the same query using the [query builder](#query-builder-for-list-of-s-cerevisiae-with-taxon-id-of-559292), I got more genes than the provided yeast genes. 

![Screenshot 2024-10-14 at 8 39 11 PM](https://github.com/user-attachments/assets/df13348a-0f27-42f2-8bef-08a3ba9fae2e)

Currently, the gene tables in the server for PPI and GRN are in union. There are total of 7016 genes in the server, 7173 genes in yeast genes list and 7337 genes in the gene query by query builder. After investigation, all genes present in the server database are also found in AllianceMine’s gene query by the builder. Additionally, the query builder includes an extra set of [321 genes](https://lmu.box.com/s/3gyzly2cwxpf05zesk2g599pwe8bm2rk). Among these additional genes, **150** do not have associated display names. Of the **7016 genes** present in the server database, [1639](https://lmu.box.com/s/32hvgl0n050lp5myehaqbnefcwqyq0if) have differing display names in the query builder, and within those **1639**, **1618** lack display names entirely.

**Questions: Should we add source columns to the gene table? If we add all the genes to the gene table, then it's possible to have gene without connections. Then it's harder to tell whether this gene comes from which source.**
*** [KD] I'm not sure what is being asked, but I'm looking at the list of 321 genes from the query builder.
**** Anything that has a systematic name that begins with "YSC", for example "YSC0058" represents a gene that is not in the S288c strain of yeast that the genome is based on.  We don't need to have those in our database.

### Protein-Protein Interactions and Proteins

This is how PPI currently generated:

![ppi](https://github.com/user-attachments/assets/bb749700-a771-41e2-8a3b-26f41b528a51)

I created a [query](#query-builder-for-ppi) for all the PPI in one query, and here is the comparison:

![ppi interactions](https://github.com/user-attachments/assets/7b356696-9c18-469b-97a6-ca6bead5e3d3)

We can see that even though some interactions are missing in the AllianceMine database, there are significantly more missing interactions in the server than in AllianceMine. Additionally, it's reasonable for AllianceMine to miss some interactions compared to the ones on the server because of the different time stamps. 

I also investigated the proteins. I created a [query builder](#query-builder-for-proteins) to query all genes that have proteins.

![proteins in interactions](https://github.com/user-attachments/assets/dfcb02cb-cf0c-4c2a-beb3-efebae3a310e)
![total proteins](https://github.com/user-attachments/assets/788e8a65-1d58-4eec-983e-9becfa95cb5b)

From the Venn diagram, we can see that querying all PPI at once captured all the proteins in PPI, just missing some interactions. We also see that the server is missing several proteins. 

# Proposed Solutions

## GRN

**Solution 1: Instead of query regulators, query all genes, then follow original procedures.**
![solution 2](https://github.com/user-attachments/assets/57024133-c592-407e-9460-7c22b36f1113)

|             **Pros:**     | **Cons:** |
   |---------------------------|-----------------|
   |✅ Capture all networks|❌ Requires many queries. |

But when I look further into how the networks are queried, it's the same as querying all the regulations with filtering.

**Solution 2 [Preffered]: Query the network by requesting the list of regulations in one request.**

![solution 1](https://github.com/user-attachments/assets/43aced6e-1d57-4d8d-a351-674cc3376c17)

The AllianceMine network provides a comprehensive list of all networks. A network can be missing when we query at different times.
   |             **Pros:**     | **Cons:** |
   |---------------------------|-----------------|
   |✅ Query all regulatory networks in one request.| |
   |✅ Capture all genes.          | | 

## PPI
**Solution: Query all genes and proteins in one query, and query all the interactions in one query**

![ppi new query](https://github.com/user-attachments/assets/2f1c6fa9-4c28-439c-a7be-1330727e39e7)
   |             **Pros:**     | **Cons:** |
   |---------------------------|-----------------|
   |✅ Reduce significant queries to the service.| |
   |✅ Capture all proteins.          | | 
   |✅ Capture all interactions.          | |


# Appendix

 #### GRN Network AllianceMine Query Builder
<img width="389" alt="image" src="https://github.com/user-attachments/assets/44967a6d-55ab-4ebf-99f7-1df4d54f0b69">

 #### Regulators Query
<img width="419" alt="image" src="https://github.com/user-attachments/assets/543d9d03-3944-4cc7-aa02-f11b620d9e77">

 #### Query Builder for List of S. cerevisiae with taxon ID of 559292
![Screenshot 2024-10-14 at 8 52 06 PM](https://github.com/user-attachments/assets/a7b6bc74-327f-4c06-aa29-9c4f9d1d4c80)

 #### Query Builder for PPI
![Screenshot 2024-10-15 at 1 52 36 PM](https://github.com/user-attachments/assets/46f888ef-50cf-4c3d-9854-35f21904ce23)

 #### Query Builder for Proteins
![Uploading Screenshot 2024-10-15 at 2.11.23 PM.png…]()
