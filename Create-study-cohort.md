- [6.2 Overall Training Dataset](#62-overall-training-dataset)
  - [6.2.0 Deidentify the Data](#620-deidentify-the-data)
  - [6.2.1 Overview of Cohort Creation](#621-overview-of-cohort-creation)
  - [6.2.2 Connect to Postgres Database](#622-connect-to-postgres-database)
  - [6.2.3 Convert Data to CSV](#623-convert-data-to-csv)
  - [6.2.4 Create Patients Table](#624-create-patients-table)
  - [6.2.5 Create Medevid Table](#625-create-medevid-table)
  - [6.2.6 Join Patients to Medevid](#626-join-patients-to-medevid)
  - [6.2.7 Create Transplant Waitlist Features](#627-create-transplant-waitlist-features)
  - [6.2.8 Create Partition Data](#628-create-partition-data)
  - [6.2.9 Join patients_medevid_waitlist Table to the Partition Index](#629-join-patients_medevid_waitlist-table-to-the-partition-index)
    - [6.2.9.1 Calculate Demographic Subtotals Per Partition](#6291-calculate-demographic-subtotals-per-partition)    
  - [6.2.10 Get Pre-ESRD Claims Data](#6210-get-pre-esrd-claims-data)    
  - [6.2.11 Create Claims Tables](#6211-create-claims-tables)    
  - [6.2.12 Map Diagnosis Codes (drg_cd) to Primary Diagnosis Codes (pdgns_cd)](#6212-map-diagnosis-codes-drg_cd-to-primary-diagnosis-codes-pdgns_cd)
  - [6.2.13 Get pre-2011 pre-ESRD Claims Data](#6213-get-pre-2011-pre-ESRD-claims-data)    
  - [6.2.14 Diagnosis Groupings](#6214-diagnosis-groupings)    
  - [6.2.15 Aggregate pre-ESRD Claims Data](#6215-aggregate-pre-esrd-claims-data) 
  - [6.2.16 Join the preesrdfeatures Tables to the Partition Index](#6216-join-the-preesrdfeatures-tables-to-the-partition-index)    
  - [6.2.17 Map ICD-9 to ICD-10](#6217-map-icd-9-to-icd-10)    
  - [6.2.18 Prepare Data for Modeling](#6218-prepare-data-for-modeling)    
  - [6.2.19 Impute Missing Values](#6219-impute-missing-values)    
  - [6.2.20 Utility Files](#6220-utility-files)
    - [dx_mappings_ucsf.csv](#dx_mappings_ucsfcsv)
    - [2017_I9gem_map.txt](#2017_I9gem_maptxt)
    - [icd10_ccs_codes.R](#icd10_ccs_codesr)
    - [icd10_dx_codes.txt](#icd10_dx_codestxt)
    - [icd9_ccs_codes.R](#icd9_ccs_codesr)
    - [icd9_dx_2014.txt](#icd9_dx_2014txt)
    - [imputation_rules.xlsx](#imputation_rulesxlsx)
    - [pre_esrd_ip_claim_variables.R](#pre_esrd_ip_claim_variablesr)          
    - [pre_esrd_hh_claim_variables.R](#pre_esrd_hh_claim_variablesr)        
    - [pre_esrd_hs_claim_variables.R](#pre_esrd_hs_claim_variablesr)        
    - [pre_esrd_op_claim_variables.R](#pre_esrd_op_claim_variablesr)        
    - [pre_esrd_sn_claim_variables.R](#pre_esrd_sn_claim_variablesr)        
    - [pre_esrd_pre2011_claim_variables.R](#pre_esrd_pre2011_claim_variablesr)   
    - [setfieldtypes.R](#setfieldtypesr)
  - [6.2.21 Documentation of the Training Dataset](#6221-documentation-of-the-training-dataset)

The source data for building the overall training dataset was obtained from the United States Renal Data System (USRDS), the national data registry developed from resources initiated by the Centers for Medicare & Medicaid Services (CMS) and its funded end-stage kidney disease (ESKD) networks and subsequently maintained by the National Institute for Diabetes and Digestive and Kidney Diseases (NIDDK). USRDS stores and distributes data on the outcomes and treatments of chronic kidney disease (CKD) and ESKD population in the U.S.
*(Note: to be consistent with USRDS terminology for data tables, this document uses end stage renal disease - ESRD - instead of ESKD.)* To better understand the data, data profiling was performed on the demographic variables and the outcome variable of interest (mortality in the first 90 days of dialysis). 
Information on constructing the outcome variable can be found in [Section 6.2.4 Create Patients Table](#624-create-patients-table).

# 6.2 Overall Training Dataset 

Section 6.2 details the methodology used to create the overall training dataset. A high level overview of the tables used for the training dataset can be found in [Section 6.2.1 Overview of Cohort Creation](#621-overview-of-cohort-creation) and results in a final dataset with 1,150,195 observations and 188 variables. The final dataset used for modeling is stored in PostgreSQL (Postgres) tables called `medxpreesrd`for the non-imputed variables and `micecomplete_pmm`for the imputed variables (5 sets of imputations were generated; more information on imputations can be found in [Section 6.2.19 Impute Missing Values](#6219-impute-missing-values)).

The construction of `medxpreesrd` involves using more than 20 USRDS data tables, as well as publicly available data, for mapping diagnosis codes to groupings.  

All scripts are located in the DataSet/ directory on GitHub.
 
Two types of files are involved in constructing `medxpreesrd`:
1) Sequential scripts - these have the prefix **S0-, "S1-"**, etc. to indicate the sequence in which they are run
2) Utility scripts - these create the data used by the sequential scripts

Other resources that could be helpful to users include:
- [USRDS Researcher's Guide](https://www.usrds.org/media/2211/usrds_res_guide_app_b_datafiledescrip_16.pdf) 
- [USRDS Researcher's Guide Appendix A](https://www.usrds.org/media/2457/usrds_res_guide_appendix_a-2020.pdf)
- [USRDS Researcher's Guide Appendix B](https://www.usrds.org/media/2458/usrds_res_guide_appendix_b_2020.pdf)
- [USRDS Researcher's Guide Appendix C](https://www.usrds.org/media/2459/usrds_res_guide_appendix_c_2020.pdf)
- [USRDS Researcher's Guide Appendix D](https://www.usrds.org/media/2460/usrds_res_guide_appendix_d_2020.pdf)
