# Introduction

This documentation focusses on running EPA 2021 Emission Modeling Platform (EMP). The discussions below serves as supplements to overall concepts provided in [Overall Instructions on Running SMOKE using EPA's Emissions Modeling Platforms](https://github.com/CEMPD/SMOKE/wiki/Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms) 


# Obtaining 2021 EMP packages

Information and relevant data of the EMP 2021 are hosted in [EPA 2021 Emissions Modeling Platform](https://www.epa.gov/air-emissions-modeling/2021-emissions-modeling-platform). Similarly to earlier EMP version, data of the EMP 2021 can be downloaded by clicking on  [2021 Data Files and Summaries](https://gaftp.epa.gov/Air/emismod/2021/) to go to the download area.A documentation file [info_2021hb_package_24may2024.txt](https://gaftp.epa.gov/Air/emismod/2021/info_2021hb_package_24may2024.txt) contains details about the platform, requirements, and installation instructions for EMP 2021.

# Obtaining model-ready emission input files
 
Refer to the [Instructions for downloading data of 2021 CMAQ Modeling Platform on CMAS Open Data Warehouse](https://2021platform.s3.amazonaws.com/readme.html). Model-ready input files for base year 2021 and for 12US1 model domain and for CB6AE7 chemistry mechanism are provided as merged emission files [`merged_nobeis_norwc`](https://2021platform.s3.amazonaws.com/index.html#2021platform/12US1/emis/smoke_out/2021hb_cb6_21k/12US1/cmaq_cb6ae7/merged_nobeis_norwc/) and as [pre-merged emission files](https://2021platform.s3.amazonaws.com/index.html#2021platform/12US1/emis/2021hb_cb6_21k/premerged/)

NOTE:
* **_"merged"_** and **_"premerged"_** are in reference to how nonpoint emissions are treated; they are both accompanied with same set of [point emission files](https://2021platform.s3.amazonaws.com/index.html#2021platform/12US1/emis/smoke_out/2021hb_cb6_21k/12US1/cmaq_cb6ae7/)
* The naming of merged emission files `merged_nobeis_norwc` indicates that emissions from biogenic (beis) and residential wood combustion (rwc) were not merged into the merged files. Therefore, emissions from rwc, provided in the _premerged_ files, should be provided to air quality model (e.g., CMAQ) along with merged emission file. For biogenic emission, either the premerged biogenic emissions (beis4) should be included or using the inline biogenic emission model in CMAQ. 

# Obtaining MCIP files
Refer to the [Instructions for downloading data of 2021 CMAQ Modeling Platform on CMAS Open Data Warehouse](https://2021platform.s3.amazonaws.com/readme.html) to download MCIP file for EMP 2021 ([direct link](https://2021platform.s3.amazonaws.com/index.html#2021platform/12US1/mcip))