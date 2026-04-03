# Schema Overview
The full database schema can be viewed [here](https://github.com/dondi/GRNsight-archive/blob/main/documents/SDF/CMSI_402/spring_2020/Alexia%20Filler/Expression%20Database%20Schema.pdf).

## Processing Data for Database
The following image shows the general flow of how data was converted from the format provided by Dr. Dahlquist's Biological Databases class into the format used in the expression database:
![A diagram explaining data manipulations for expression database](https://github.com/dondi/GRNsight/blob/master/documents/SDF/CMSI_402/spring_2020/Alexia%20Filler/ExpressionDbLayoutImageSmall.jpg)
Essentially, we want to create a new row for each expression data timepoint. This means that a good deal of data is repeated, but this is necessary for the sake of making the database easy to query.

I manually made these manipulations in an Excel workbook. This workbook can be found in the shared GRNsight Box folder within the GRNsight Expression folder. The file is named ExpressionDataManipulations.xlsx, and is from this workbook that I was able to extract the finalized ExpressionData.csv which contains all the data used to populate the expressiondata table in the database. The ExpressionDataManipulations workbook will be the most helpful resource for future users who wish to upload their data to the expression database in the proper format. I did not automate this process, but I imagine it would not be terribly difficult for a future student to do so, especially since all of the formulas exist in the workbook.

## Uploading to the Database
I put my data into the database by
1. creating the table within the database with all of the correct columns and data types
2. putting the desired data for the table into a CSV file format
3. using `scp` to securely copy the CSV file from my local machine to the EC2 instance
4. using the \copy process within the database to copy the data within the CSV file from its location on the EC2 to the desired table in the database

I never appended data to an existing table, although I am sure it will involve some INSERT command (look [here](https://www.postgresqltutorial.com/postgresql-insert/)) combined with some method of using \copy within the database to insert new data from a CSV into the table. (Whoever is tasked with doing this should populate this wiki with more data.)
## Table Columns and Details

### expressiondata
* _sortindex_: an arbitrary ordered numbering of each row (Ex: 1, 2, 3...)
* _id_: a unique identifier for each gene, same as systematic_name in degradationrates and productionrates tables (Ex: YAL001C)
* _standardname_: a unique identifier for each gene, same as standard_name in degradationrates and productionrates tables (Ex: TFC3)
* _author_: last time of the primary author of the publication from which the data originates (Ex: Barreto)
* _sampleid_: contains the full entry of strain, expression type, and timepoints -- was used in original data given to me to create these tables (Ex: dCIN5_LogFC_t15-1)
* _expression_: the actual expression data (Ex: -0.2983)
* _timepoints_: the timepoint value drawn from sampleid (Ex: 15, 30, 60...)
* _dataset_: full dataset name that user selects from front end -- contains author, year of publication, and strain data (Ex: Dahlquist_2018_dcin5)

### degradationrates
* _systematic_name_: a unique identifier for each gene, same as systematic_name in productionrates table and id in expressiondata table (Ex: YAL051W)
* _standard_name_: a unique identifier for each gene, same as systematic_name in productionrates table and standardname in expressiondata table (Ex: PDR3)
* degradation_rate: the actual degradation rate data (Ex: 0.0835)

### productionrates
* _systematic_name_: a unique identifier for each gene, same as systematic_name in degradationrates table and id in expressiondata table (Ex: YAL051W)
* _standard_name_: a unique identifier for each gene, same as systematic_name in degradationrates table and standardname in expressiondata table (Ex: PDR3)
* degradation_rate: the actual production rate data (Ex: 0.2718)

### expressionmetadata
* _sample_id_: a combination of the pubmed id and some digit listing the sample number in some experiment/publication (Ex: 122697421)
* _pubmed_id_: the pubmed id associated with the experiment/publication (Ex: 12269742)
* _control_yeast_strain_: name of the control yeast strain in the experiment/publication (Ex: S288C)
* _treatment_yeast_strain_: name of the treatment yeast strain in the experiment/publication (Ex: S288C)
* _control_: controlled variable of the experiment/publication (Ex: No Thiuram)
* _treatment_: treatment used in the non-control group in the experiment/publication (Ex: Thiuram)
* _concentration_value_: concentration of treatment (Ex: 75)
* _concentration_unit_: concentration unit of treatment (Ex: uM)
* _time_value_: timepoint values (Ex: 15, 30, 120...)
* _time_units_: units of timepoint values (Ex: m)
* _number_of_replicates_: number of replicates in the experiment/publication (Ex: 3)
* _expression_table_: name of the expression table associated with all this data (Ex: Kitagawa_2002_log2_expression)

### refs
* _pubmed_id_: the pubmed id associated with the experiment/publication (Ex: 12269742)
* _authors_: list of authors credited for the experiment/publication (Ex: Kitagawa E., Takahashi J., Momose Y., Iwahashi H.)
* _publication_year_: year of publication of the experiment/publication (Ex: 2002)
* _title_: title of the experiment/publication (Ex: The short-term response of yest to potassium starvation)
* _doi_: the doi associated with the experiment/publication (Ex: 10.1021/es015705v)
* _ncbi_geo_id_: the geo id associated with the experiment/publication (Ex: GSE9336)