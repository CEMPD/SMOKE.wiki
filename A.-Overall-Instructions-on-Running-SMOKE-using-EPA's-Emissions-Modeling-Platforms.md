## Introduction

This documentation is intended to help users run SMOKE via EPA's [Emissions Modeling Platforms](https://www.epa.gov/air-emissions-modeling/emissions-modeling-platforms). The [SMOKE User's Manual (v5.1)](https://cmascenter.org/smoke/documentation/5.1/html/) details the individual SMOKE programs including input and output file formats, and program settings. The sections below discuss how the run scripts provided by the modeling platform are structured to run SMOKE and how users might need to modify those run scripts and their settings depending on the modeling being done.

(This document is still being developed and incomplete at this time)

## Overview

EPA releases their own Emissions Modeling Platforms (EMP) which provide a full set of emissions inventories, other data files, run scripts, and helper tools for running SMOKE. A modeling platform is for a particular base year and may include future years.

Emissions are processed by **sector** which are groupings of emission inventories based on how the emissions are produced. Some examples of sectors include:

|Sector Name|Description|
|-|-|
|airports|Aircraft and ground support equipment|
|livestock|Agricultural livestock|
|onroad|Vehicles driving on roads|
|ptegu|Point source electric generating units (EGUs)|

Command-line run scripts are used to
* Manage running the individual SMOKE programs
  * Some SMOKE programs only need to be run once per sector, others need to be run multiple times (e.g. Smkmerge is run once per day in the modeling episode)
  * Make sure dependent programs are run in sequence
    * Smkinven must be run first
    * Spcmat, Grdmat, and Temporal depend on Smkinven intermediate files
    * Smkmerge combines intermediate files from all the prior programs
* Coordinate inputs and settings across multiple SMOKE programs
* Ensure consistent naming of intermediate and output files

## System Requirements
* Linux OS system (e.g., Ubuntu, CentOS, Fedora)
* The run scripts included in EPA's EMP use C-shell, referenced at the top of all scripts as: "#/bin/csh". If /bin/csh is not available on your system, but /bin/tcsh is, you may need to either edit all run scripts to say /bin/tcsh at
the top, or create a softlink in which /bin/csh -> /bin/tcsh
* Python version 3.0 or later, along with select python libraries. Many of the helper scripts included in EMP package use python. The python scripts within this package reference '#!/usr/bin/env python' and may need to be changed for a new computing platform.
All of the scripts have been updated for Python 3.5 to match the configuration on EPA's cluster. Using Python 2.7 requires the "future" modules. In most cases that can be done by running: `sudo pip install future`.
* (Optional) SMOKE and IOAPI executables: EPA's EMP is provided with pre-compiled version of SMOKE and IOAPI (SMOKE v5.0 and IOAPI v3.2 as for EMP 2020). These pre-compiled executables were specifically compiled for EPA's cluster system and may or may not be executed on a different system. (See _**Incompatible SMOKE's pre-compiled executables**_ in the **Troubleshooting** section for more information). In this case, SMOKE's executables must be re-compiled for this system that they are running on (See [SMOKE Installation Instructions](https://github.com/CEMPD/SMOKE/wiki/B.-Instructions-for-SMOKE-Installation) for how-to).

## Installing a Emission Modeling Platform (EMP)

In general speaking, information on all existing versions of EMP are provided in [U.S. EPA's Air Emissions Modeling Platforms website](https://www.epa.gov/air-emissions-modeling/emissions-modeling-platforms). For each version of EMP, EPA provides the data files and run scripts to download. Specific instructions for EMP versions 2020 - 2022 are provided in this SMOKE Wiki (e.g., instructions [EPA's 2022v1 Emissions Modeling Platform](https://github.com/CEMPD/SMOKE/wiki/EPA's-2022v1-Emissions-Modeling-Platform)). Instructions for earlier EMP versions are not provided in this SMOKE Wiki but in overall should be similar to [2020 - 2022 EMP](https://www.epa.gov/air-emissions-modeling/2020-2022-air-emissions-modeling-platforms).

The U.S. EPA released each EMP with data files and run scripts for users to process emissions, using SMOKE, for their specific case studies. Model-ready emission input files from each EMP could also be provided for entire CONUS plus portions of Canada/Mexico and for specific chemistry mechanism (e.g., CB6R3AE7). These model-ready emission files could be directly used for studies that utilize same model domains and chemistry mechanism, minimizing the need for processing with SMOKE. Details on obtaining model-ready emission files for 2020 - 2022 EMP are provided in their corresponding instruction pages ([2022v1](https://github.com/CEMPD/SMOKE/wiki/A.1.-EPA's-2022v1-Emissions-Modeling-Platform), [2021](https://github.com/CEMPD/SMOKE/wiki/A.2.-EPA's-2021-Emissions-Modeling-Platform), [2020](https://github.com/CEMPD/SMOKE/wiki/A.3.-EPA's-2020-Emissions-Modeling-Platform)). 

## Obtaining meteorology input files
Meteorology input files that had been processed by the [Meteorology-Chemistry Interface Processor (MCIP)](https://github.com/USEPA/CMAQ/tree/main/PREP/mcip) are required for processing emissions from several sectors including biogenics (beis4), onroad, onroad_ca_adj, dust (afdust/canada_afdust/canada_ptdust), and point sources if Laypoint program is used to calculate plume rise. 

MCIP data is not included in the EMP package but provided as component of the EPA's air modeling platforms for 4 km, 12 km and 36 km modeling domains (Note: not all MCIP files for all domain resolutions available for each air quality modeling platform). Certain processing tool, such as [the I/O API M3WNDW](https://www.cmascenter.org/ioapi/documentation/all_versions/html/M3WNDW.html), could be employed for subsetting MCIP file to a smaller domains. MCIP files can be obtained from [CMAS Data Warehouse](https://registry.opendata.aws/cmas-data-warehouse/). Instruction on obtaining MCIP files for 2020 - 2022 EMP modeling year are provided in their corresponding instruction pages.

NOTE: The inventory year is not necessarily must be same as modeling year (e.g., EMP 2022 can be processed to model air quality in 2023 using MCIP files for 2023). Furthermore, not all sectors require MCIP files to process their emissions. See notes on **Customizing EMP setups for new system** for settings that might need to be made for SMOKE to find and read meteorology input files.

## Customizing EMP setups for new system

Each EMP comes with a _`directory_definitions.csh`_ script (located in `$CASE_ROOT/scripts/directory_definitions.csh`, definition of "$CASE_ROOT" will be discussed later) which defines values of set of environmental variables controlling path to key directories and settings of the EMP. This _`directory_definitions.csh`_ script should be modified to corresponding data structure of the new system.

In the following are list of variables of which value need to be changed in order to run EPA's EMP or adapting EMP for a new modeling study on a new system

* **`INSTALL_DIR`**: Path to top-level directory where the EMP packages are downloaded to.
* **`MET_ROOT`**: Location of MCIP input files (also see note on `ASSIGNS_FILE`)
* **`CASE`**: Specifies a specific emission scenarios in an EMP. For example, the 2020 EMP has `2020ha2_cb6_20k` for base year 2020; the 2022v1 EMP has `2022hc_cb6_22m` for base year 2022 and `2026hc_cb6_22m` for future year 2026 and so on.
* **`PROJECT_ROOT`**: Typically defined as $INSTALL_DIR and should not be changed; specifies top-level directory where `$CASE` and other directories are located in (see note on [Directory Structure](https://github.com/CEMPD/SMOKE/wiki/Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms#directory-structure))
* **`CASE_ROOT`**: Typically defined as $PROCASE_ROOT/$CASE and should not be changed; specifies directory where SMOKE input and output files located in.
* **`REGION_ABBREV`**: Specifies model grid ID used in output filename labeling
* **`REGION_IOAPI_GRIDNAME`**: Specifies model grid ID in the `$GRIDDESC` (which defined in EMP run script) 
* **`ASSIGNS_FILE`**: Should not be changed. The content of $ASSIGNS_FILE also should not be changed except for filename pattern of MCIP files if not match the filenames in `$INSTALL_DIR/met`. Generally speaking, the `ASSIGNS_FILE` utilizes Linux command to infer filename of MCIP input files from the episode date, but the inferred file naming may not match the input files (e.g., `GRIDCRO2D.12US1.35L.YYYYMMDD.nc` vs `GRIDCRO2D.12US1.35L.YYMMDD.ncf`)
* **`MODEL_LABEL`**: This variable should not be changed. The `$ASSIGNS_FILE` use value of `$MODEL_LABEL` to infer location of SMOKE executable files (e.g., `$INSTALL_DIR/smk5.0/Linux2_x86_64ifort`) and other EMP helper scripts.
* (Optional) **`SMOKE_LOCATION`**: By default, SMOKE uses pre-compiled executables provided with the EMP (e.g., executables in `$INSTALL_DIR/smk5.0/Linux2_x86_64ifort`. However, these executables were compiled specifically for EPA's system and may not work on the new system. Specifying `SMOKE_LOCATION` to use a customized SMOKE executable on the new system.
```
setenv SMOKE_LOCATION /proj/ie/proj/SMOKE/SMOKE_INSTALL/Linux2_x86_64ifort
```
* (Optional) **`IOAPI_LOCATION`**: By default, SMOKE uses pre-compiled I/O API executables under `$INSTALL_DIR/ioapi`. Similarly to SMOKE pre-compiled executables, the I/O API may not work on the new system. Specifying `IOAPI_LOCATION` to use a customized IOAPI executable on the new system.
```
setenv IOAPI_LOCATION /proj/ie/proj/SMOKE/htran/ioapi-3.2/Linux2_x86_64ifort
```
* Settings of other variables should not be changed
* Settings of `EMF`* variables are not relevant on non-EPA system and could be ignored 


## Directory Structure

The following are typical directory structure under `$INSTALL_DIR` which is the top-level directory where the EMP should be downloaded to:

_**`CASE`**_ (e.g., `2020ha2_cb6_20k`): contains the input inventories and run scripts for the "2020ha2_cb6_20k" case. A case is a way of referring to the inputs and settings used for your modeling scenario. This particular case naming scheme is used in the EPA's emissions modeling platforms.

_**`ge_dat`**_: contains general ancillary files including those related to speciation, spatial allocation (gridding),
  temporalization profiles and profile cross-reference files. This data is not case-specific.

_**`ioapi`**_: contains precompiled utility programs from the [I/O API library](https://cmascenter.org/ioapi/) and provided with the EMP (also see note on  _**Incompatible SMOKE's pre-compiled executables**_ in the **Troubleshooting** section for more information)

**_`smoke5.0`_**: contains individual precompiled SMOKE executable programs (e.g. Smkinven, Grdmat, Spcmat, etc.) and various helper scripts; provided with the EMP. (See note on _**Incompatible SMOKE's pre-compiled executables**_ in the **Troubleshooting** section for more information). Note that the helper script came with one version of the EMP may not work with other version of the EMP.

### Case-specific directories (`$CASE_ROOT`)

* _inputs_: contains emission inventories for the year 2020 including national CEMS emissions, nonroad inventories and onroad activity data, and point and nonpoint inventories
* _intermed_: contains intermediate output files and log files from SMOKE core programs 
* _premerged_: contains output files from **`smkmerge`** program for nonpoint source sector and airport sector. These output files can subsequently be merged by using **`mrggrd`** program
* _reports_: contains output report file in ascii format created by **`smkreport`** program
* _scripts_: contains directory_definitions.csh, helper files and SMOKE running scripts for nonpoint, point, biogenic and onroad sectors
* _smoke_out_: contains SMOKE output files for point and merged files from mrggrd for nonpoint source sectors. The output files are grouped by model domain and chemistry mechanism


## Run Script Structure

Run scripts are located in the case directory **`$CASESCRIPTS`** and are organized by sector: `biogenics`, `nonpoint`, `onroad`, and `point`. The `merge` directory contains scripts for merging multiple sectors together.

### `$CASESCRIPTS/nonpoint`
* Containing run scripts for nonpoint sectors including `afdust`, `rail`, `np_oilgas`, `np_solvents`, `rwc`, `nonpt`, `livestock`, `fertilizer`, `nonroad`, other nonpoint sectors in Canada and Mexico including `canmex_area`, `canada_afdust`, `canada_onroad`, `mexico_onroad`, `canmex_ag`
* There is one run script for each source sector (unlike for point source sectors where the run scripts are made into two parts): annual or monthly run scripts.
* Annual scripts: emission inputs are estimated annually
* Monthly scripts: emission inputs are estimated monthly
* By default, outputs of nonpoint sectors are written to `$PROJECT_ROOT/$CASE/premerged/$SECTOR`, and they can be subsequently merged with 2D or 3D gridded outputs of other source sectors
* Notes on nonpoint sectors (taken from [info_2020ha2_package_22sep2023.txt](https://gaftp.epa.gov/Air/emismod/2020/info_2020ha2_package_22sep2023.txt)):
  * `afdust`: Particulate emissions from fugitive dust sources. This sector is processed in two steps. The first (Annual_afdust_12US1_*) processes the annual inventory, and the second (Annual_afdust_adj_12US1*) applies adjustments (transportable fraction and meteorologically-based) and outputs the adjusted emissions under the sector name "afdust_adj". The afdust scripts must be run in that order.
  *  `canada_afdust`: Particulate emissions from fugitive dust sources in Canada. This sector was called "othafdust" in modeling platforms prior to 2020. Just like with afdust, this sector is processed in two steps. The first (Annual_canada_afdust_12US1_*) processes the annual inventory, and the second (Annual_canada_afdust_adj_12US1*) applies adjustments (transportable fraction and meteorologically-based) and outputs the adjusted emissions under the sector name "canada_afdust_adj". The `canada_afdust` scripts must be run in that order. Fugitive dust emissions in Mexico are included in the othar sector and do not need the same transportable fraction and meteorological adjustments that the Canada fugitive dust emissions in `canada_afdust` do.
  * `canada_onroad`: Mobile onroad source emissions from Canada. This sector was called "onroad_can" in modeling platforms prior to 2020.
  * `canmex_ag`: Area source emissions from Canada and Mexico agricultural sources. In emissions modeling platforms prior to 2020, only Canada ag sources were processed separately, but now both Canada and Mexico ag sources are processed together, all as area sources.
  * `canmex_area`: Area source emissions from Canada and Mexico, including mobile nonroad. This sector was called "othar" in modeling platforms prior to 2020.
  * `fertilizer`: Agricultural emissions from fertilizer (ammonia). Fertilizer emissions are not included in the sector merge because CMAQ was run with the bidirectional flux option for this case, but fertilizer emissions and scripts are provided in this package for those who wish to run this sector. The fertilizer inventory in this package is from 2020NEI and may not match the actual fertilizer emissions calculated inline by CMAQ.
  * `livestock`: Agricultural emissions from livestock. This is mostly ammonia, but includes other pollutants from livestock sources as well.
  * `mexico_onroad`: Mobile onroad source emissions from Mexico. This sector was called "onroad_mex" in modeling platforms prior to 2020.
The onroad Mexico emissions inventory includes pre-speciated VOC emissions for an older CB6 mechanism, so there is an extra script for this sector to convert those emissions to the newer CB6 mechanism needed for CMAQ. This extra script is called *_part2_combine.csh and uses the combine utility to perform the CB6 mechanism conversion. The combine program is included, pre-compiled, in the SMOKE package along with pre-compiled SMOKE executables and I/O API utilities. To help make the distinction between emissions for the two CB6 mechanisms, older CB6 emissions use the sector name "mexico_onroad_cb6orig". The combine post-processing step creates emissions files with the final sector name "mexico_onroad".
  * `nonpt`: Area source emissions not included in other sectors.
  * `nonroad`: Off highway mobile source emissions. EPA processed this sector using a new SMOKE feature supporting output of multiple subsector emissions files in a single SMOKE run. Specifically, SMOKE outputs diesel and gas (including all non-diesel fuels such as LPG
and CNG) in separate emissions files as if they are different sectors, in addition to the total nonroad emissions. By default, the scripts included in this package will output separate emissions for gas and diesel (in addition to the total nonroad emissions). To turn off this option and have SMOKE only generate a single nonroad emissions file per day, set environment variable `SMK_SUB_SECTOR_OUTPUT_YN` to N.
  * `np_oilgas`: Area source oil and gas emissions.
  * `np_solvents`: Area source emissions from solvents.
  * `onroad`: On highway mobile source emissions, excluding California. This sector is processed using SMOKE-MOVES with multiple scripts as described in section 4B of [info_2020ha2_package_22sep2023.txt](https://gaftp.epa.gov/Air/emismod/2020/info_2020ha2_package_22sep2023.txt). EPA processed this sector using a new SMOKE feature supporting output of multiple subsector emissions files in a single SMOKE run. Specificially, SMOKE-MOVES outputs diesel and gas (including all non-diesel fuels such as E-85) as separate emissions files as if they are different sectors, in addition to the 
total onroad emissions. By default, the scripts included in this package will output separate emissions for gas and diesel (in addition to the total sector emissions). To turn off this option and have SMOKE only generate a single emissions file per day, set environment variable `SMK_SUB_SECTOR_OUTPUT_YN` to N.
  * `onroad_ca_adj`: On highway mobile source emissions, California only. This sector is processed using SMOKE-MOVES with multiple scripts as described in section 4B of [info_2020ha2_package_22sep2023.txt](https://gaftp.epa.gov/Air/emismod/2020/info_2020ha2_package_22sep2023.txt). EPA processed this sector using a new SMOKE feature supporting output of multiple subsector emissions files in a single SMOKE run. Specificially, SMOKE-MOVES outputs diesel and gas (including all non-diesel fuels such as E-85) as separate emissions files as if they are different sectors, in addition to the 
total onroad emissions. By default, the scripts included in this package will output separate emissions for gas and diesel (in addition to the total sector emissions). To turn off this option and have SMOKE only generate a single emissions file per day, set environment variable `SMK_SUB_SECTOR_OUTPUT_YN` to N.
  * `rail`: Area source railway emissions
  * `rwc`: Area source residential wood combustion emissions


### `$CASESCRIPTS/point`
* Containing run scripts for point sectors including `ptnonipm`, `pt_oilgas`, `ptfire`, `ptegu`, `ptagfire`, `ptfire-rx`, `pt-wild`, `cmv_c1c2`, `cmv_c3_12`, `airport` and other point sectors in Canada and Mexico including `canada_og2D`, `canada_ptdust`, `canmex_point`
* Run scripts for each point sectors are made into two parts: 'onetime' and 'daily' run scripts; the 'onetime' script
must be run first.
* Onetime run scripts:
* Daily run scripts:
* By default, outputs of point sectors are written to `$PROJECT_ROOT/$CASE/smoke_out/$CASE/$REGION_ABBREV/$EMF_SPC/$SECTOR`
* Notes on sectors (taken from [info_2020ha2_package_22sep2023.txt](https://gaftp.epa.gov/Air/emismod/2020/info_2020ha2_package_22sep2023.txt)):
  * `airports`: unlike other point source sectors, `airports` is treated as low-level point sources (no inline files) and their outputs are written to `$PROJECT_ROOT/$CASE/premerged/$SECTOR` as 2D gridded emission files
  * `canada_og2d`: Point source emissions from low-level Canada upstream oil and gas sources. All emissions in this sector are low-level only (no inline files)
  * `canada_ptdust`: Point source particulate emissions from fugitive dust sources in Canada. This sector was called "othptdust" in modeling platforms prior to 2020. In Canada, dust emissions are in area source format for some sources (canada_afdust sector) and point source format for other sources (canada_ptdust sector). This is a 'point' sector with additional adjustments, and is processed via
THREE scripts: the 'onetime' script, the 'daily' script, and then the adjust script (canada_ptdust_adj), in that order. All emissions in this sector are low-level only (no inline files).
  * `canmex_point`: Point source emissions from Canada and Mexico. This sector was called "othpt" in modeling platforms prior to 2020.
This is a 'point' sector, and like all 'point' sectors, is processed via two scripts: the 'onetime' script, and the 'daily' script. The 'onetime' script must be run first. All emissions in this sector are elevated (no low-level contribution).
  * `cmv_c1c2`: Emissions from C1 and C2 commercial marine sources, including ports and navigable waterways. Includes C1/C2 marine emissions in the entire domain, including US, Canada, Mexico, and all bodies of water which lie outside the boundaries of those countries. Inventories for this sector are grid-specific and designed for the 12US1 grid, or 12km grids which are a subset of 12US1 (e.g. 12US2). Therefore, emissions are output under the sector name "cmv_c1c2_12". All emissions in this sector are elevated (no low-level contribution).
  * `cmv_c3`: Emissions from C3 commercial marine sources, including ports and navigable waterways. Includes C3 marine emissions in the entire domain, including US, Canada, Mexico, and all bodies of water which lie outside the boundaries of those countries. Inventories for this sector are grid-specific and designed for the 12US1 grid, or 12km grids which are a subset of 12US1 (e.g. 12US2). Therefore, emissions are output under the sector name "cmv_c3_12". All emissions in this sector are elevated (no low-level contribution).
  * `ptagfire`: Point source agricultural burning emissions. The ptagfire sector uses a daily point source inventory. All emissions in this sector are elevated (no low-level contribution).
  * `ptegu`: Electric generating unit emissions. This sector incorporates CEM (Continuous Emissions Monitoring) hourly emissions for a majority of sources. For ptegu there are two 'daily' scripts for different months of the year: 'summer' (May through September), 'winter' (December through February), and 'wintershld' ("shoulder" months; March/April/October/November). For sources without hourly CEM emissions, summer and winter use different hourly temporalization, and so they are run with separate inputs.  All emissions in this sector are elevated (no low-level contribution).
  * `ptnonipm`: Point source emissions from industrial activities. All emissions in this sector are elevated (no low-level contribution).
  * `ptfire-rx`: Point source emissions from year specific controlled (prescribed) burning. Fires are processed in the 'inline' format for CMAQ, and are all elevated (no low-level contribution). The two daily scripts, "lowactivity" and "highactivity", are run for different months of the year, and both must be run.
  * `ptfire-wild`: Point source emissions from year specific wild fires. Fires are processed in the 'inline' format for CMAQ, and are all 
elevated (no low-level contribution). The two daily scripts, "lowactivity" and "highactivity", are run for different 
months of the year, and both must be run.
  * `ptfire_othna`: Point source emissions from year specific controlled burning and wild fires in the rest of North America ('OTHNA' = OTHer North America), including Canada and Mexico. In addition to Canada and Mexico, fire emissions for Central America and the Caribbean are also included. Emissions from those areas are ultimately not modeled due to being outside of the 12US1 modeling domain, but they are provided for possible use in larger grids. These fires are processed in the 'inline' format for CMAQ, and are all elevated (no low-level contribution).
  * `pt_oilgas`: Point source oil and gas emissions, including emissions from offshore oil rigs in the Gulf of Mexico. All emissions in this sector are elevated (no low-level contribution).

## Run Script Variables

[document variables specific to run scripts (not SMOKE program inputs)]

* **`SECTOR`**: naming identity of the targeting sector. Helper files **`run_settings.txt`** and **`sectorlist`** will apply the specified settings to corresponding `SECTOR`
* **`EMISINV_*`** A single or multiple emission input files for point|nonpoint|onroad sectors and they are specified by `EMISINV_*` where '*' could be any letter or number and is not required to be in alphabetical or numerical order (e.g., a run script can have only `EMISINV_E` instead of `EMISINV_A` as the only emission input file). A helper script `combine_data.csh` will combine all variations of `EMISINV_*` specified in the run script to create a list file containing paths to all emission input files. This list file will be written out to `$CASEINPUTS/$SECTOR`
* **`EMISLST`** Alternative to using `EMISINV_*` to specify individual emission input files, a list file containing paths to all emission input files can be specified as `EMISLST`
* **`GSREFTMP_*`** and **`GSPROTMP_*`**: similarly to the use of `EMISINV_*` setting, the combine script `combine_data.csh` will combine all variations of speciation assignment `GSREFTMP_*` and speciation profiles `GSPROTMP_*`
* **`REPCONFIG_INV`**
* **`REPCONFIG_GRID`**
* **`REPCONFIG_TEMP`**
* **`RUN_MONTHS`**: Specifies the months that SMOKE will process emission for. If an entire calendar year is to be processed for, a list of number from 1 to 12 should be listed. By default the EMP is set up to process emissions for the full month but it could be configured to process emissions for only part of the month (See Section 12 in [info_2020ha2_package_22sep2023.txt](https://gaftp.epa.gov/Air/emismod/2020/info_2020ha2_package_22sep2023.txt))
* **`SPINUP_DURATION`**: Specifies number of spin up days preceding the months specified in `RUN_MONTHS` that emissions will be processed for. More information in Section 11 in [info_2020ha2_package_22sep2023.txt](https://gaftp.epa.gov/Air/emismod/2020/info_2020ha2_package_22sep2023.txt)
* **`SPINUP_MONTH_END`**: Specifies whether the last $SPINUP_DURATION days of quarter 2/3/4 should be run at the end of a quarter (Y), or at the start of the next quarter (N). For example, if running with SPINUP_DURATION = 10: When N (old behavior), Q1 will include 10 day spinup and end on 3/21; Q2 will cover 3/22 through 6/20. When Y, Q1 will include 10 day spinup and end on 3/31 (including all of March), remaining quarters will function as if spinup = 0.

#### **`L_TYPE`** and **`M_TYPE`**:
  * **L_TYPE**: controls _**temporal**_ program in processing daily emissions   

  * **M_TYPE**: controls **_smkmerge_** program in merging intermediate outputs from other core programs including from temporal to generate final emission output file at desire frequent
  * Values of `L_TYPE` and `M_TYPE`: 
    * `all`: Hourly emissions are calculated for every day of the modeling period. The output hourly emissions can vary between every day of the modeling period.
    * `week`: Hourly emissions are calculated for all days in one "representative" week of a month. That week is then duplicated for all weeks in the month. The output hourly emissions can vary between each day of the week, but will not vary week-to-week within the month.
    * `mwdss`: Hourly emissions are calculated for one representative Monday, representative weekday (Tuesday through Friday), representative Saturday, and representative Sunday for the month. These days are then duplicated throughout the month. The output hourly emissions can vary between Mondays, other weekdays, Saturdays and Sundays within the month, but will not vary week-to-week within the month.
    * `aveday`: Hourly emissions are calculated for one representative day of each month, meaning emissions for all days within a month are the same.

  * See Notes on [MRGDATE_FILES](https://github.com/CEMPD/SMOKE/wiki/Running-SMOKE-using-EPA%27s-Emissions-Modeling-Platforms/_edit#mrgdate_files) for additional information.

## Helper Files

### run_settings.txt 

Descriptions of run_settings.txt are as follow:

Column | Description
-- | -- 
Sector | Sector abbreviation or "all" (e.g., SECTOR in SMOKE run script)
Grid | Grid abbreviation (e.g., GRID in `ASSIGN_FILE` or in SMOKE run script)
Environment Variable Name | Lowercase name of SMOKE program (e.g., smkinven, spcmat, smkmerge)
Part | Part number cooresponding to the RUN_PART* settings in the SMOKE scripts
Start Date | Start date or 0 for programs not affected by dates in the scripts
End Date | End date or 0 for programs not affected by dates in the scripts
Value | Control - set to Y to run program and N to not run program.

* For 'Sector' column, sector-specific entries will override "all" entries.
* All rows not matching script arguments <sector>, <grid>, <partnum>, and <juldate> will be ignored for a given call to the script.
* If either columns 'Start Date' or 'End Date' are set to 0, both will be ignored.
* Lowercase values in column 'Value' are automatically converted to uppercase.
* Full-line comments can use a # sign in the first character of the line.
* End-of-line comments can use a ! sign before the comment
* `run_settings.txt` should contain no blank lines unless a comment character is provided
* A sector does not need to have its entries in run_settings.txt and "Y" in 'Value' column to have its SMOKE program processed since the defaults assumed to be "Y" for all SMOKE programs and all sectors.  However, including "Y" entries will not hurt anything.
* Sector-specific "Y" entries will override Sector = "all" "N" entries for the same grid, program, part, and date range.

Information on which PART number each SMOKE program is tied with is as the below table.


Area | Biogenic | Mobile | Point
-- | -- | -- | --
PART1 | Smkinven, Spcmat, Grdmat, Cntlmat, Grwinven | Normbeis3, Normbeis4, Metscan | Smkinven, Spcmat, Grdmat, Cntlmat, Grwinven | Smkinven, Spcmat, Grdmat, Cntlmat, Grwinven
PART2 | Temporal | Tmpbeis3, Tmpbeis4 | Temporal | Temporal
PART3 |   |   |   | Elevpoint
PART4 | Smkmerge, Mrggrid, Smk2emis | Mrggrid, Smk2emis | Movesmrg, Mrggrid, Smk2emis | Laypoint, Smkmerge, Mrggrid, Smk2emis

**NOTE**: As of EMP 2018v2 (SMOKE v4.8.1), run_settings.txt was made to support "all" or "ALL" in place of PART1, PART2, etc.

List of SMOKE programs controlled by run_settings.txt: `smkinven`, `spcmat`, `grdmat`, `smkreport`, `elevpoint`, `temporal`, `laypoint`, `smkmerge`, `mrggrid`, `smk2emis`, `emisfac`, `mbsetup`, `premobl`, `cemscan`, `cntlmat`, `grwinven`, `mrgelev`, `normbeis3`, `tmpbeis3`, `m3stat`, `domain`, `movesmrg`, `m3xtract`, `layalloc`, `normbeis4`, `tmpbeis4`


Example content `2020ha2_cb6_20k/scripts/run_settings.txt`  

```
# Sector, Grid, Environment Variable Name, Part, Start Date, End Date, Value
beis4,12US1,normbeis4,PART1,0,0,N
```

In the above example, `run_settings.txt` instructs SMOKE to not run (Value = "N") program `normbeis4` (PART1) for sector `beis4` of grid-ID `12US1`. The 2020ha2_cb6_20k platform comes with intermediate output from `normbeis4` (under 2020ha2_cb6_20k/intermed/beis4/beis_norm_emis_12US1_2020ha2_cb6_20k.ncf) and therefore there's no need to run this program again.


**Hint**: Using run_settings.txt could be handy in testing new SMOKE emission model platform. For example, one can configure `run_settings.txt` so that only one SMOKE program run at a time to check for error in input data, or to generic a specific output data. In the below example, only smkreport is set to run to generate inventory reports files for QA/QC purpose without the need to rerun smkinven, grdmat and spcmat (assuming that these programs were successfully executed earlier)

```
rwc, 12US1, smkinven, all, 0, 0, N
rwc, 12US1, spcmat, all, 0, 0, N
rwc, 12US1, grdmat, all, 0, 0, N
rwc, 12US1, cntlmat, all, 0, 0, N
rwc, 12US1, temporal, all, 0, 0, N
rwc, 12US1, smkmerge, all, 0, 0, N
rwc, 12US1, smkreport, all, 0, 0, Y
```

### sectorlist

Example of sectorlist content (excerpted from sectorlist_2022ha2_cb6_20k)

```
sector,sectorcase,sectbaseyr,mrgapproach,prevyrspinup,endzip,speciation,mergesector,projectroot
"ocean_cl2","none","2022","$OCL2ROOT$GRID$EXT","SectBaseYr","N","","Y",""
"afdust","2022hc_cb6_22m","2022","week_Y","SectBaseYr","N","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"afdust_adj","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"airports","2022hc_cb6_22m","2022","all","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"canmex_ag","2022hc_cb6_22m","2022","mwdss_N","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"canada_og2D","2022hc_cb6_22m","2022","mwdss_N","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"cmv_c1c2_12","2022hc_cb6_22m","2022","all","SectBaseYr","N","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"cmv_c3_12","2022hc_cb6_22m","2022","all","SectBaseYr","N","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"livestock","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"nonpt","2022hc_cb6_22m","2022","week_Y","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"nonroad_gas","2022hc_cb6_22m","2022","mwdss_Y","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"nonroad_diesel","2022hc_cb6_22m","2022","mwdss_Y","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"np_oilgas","2022hc_cb6_22m","2022","aveday_N","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"np_solvents","2022hc_cb6_22m","2022","aveday_N","SectBaseYr","Y","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"openburn","2022hc_cb6_22m","2022","aveday_N","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"onroad_gas","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"onroad_diesel","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"onroad_ca_adj_gas","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"onroad_ca_adj_diesel","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"canada_onroad","2022hc_cb6_22m","2022","week_N","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"mexico_onroad","2022hc_cb6_22m","2022","week_N","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"canada_afdust","2022hc_cb6_22m","2022","week_N","SectBaseYr","N","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"canada_afdust_adj","2022hc_cb6_22m","2022","all","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"canmex_area","2022hc_cb6_22m","2022","week_N","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"canmex_point","2022hc_cb6_22m","2022","mwdss_N","SectBaseYr","N","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"canada_ptdust","2022hc_cb6_22m","2022","week_N","SectBaseYr","N","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"canada_ptdust_adj","2022hc_cb6_22m","2022","all","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"pt_oilgas","2022hc_cb6_22m","2022","mwdss_Y","SectBaseYr","N","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"ptagfire","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"ptegu","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"ptfire-rx","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"ptfire-wild","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"ptfire_othna","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"ptnonipm","2022hc_cb6_22m","2022","mwdss_Y","SectBaseYr","N","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"rail","2022hc_cb6_22m","2022","aveday_N","SectBaseYr","N","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"rwc","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
"fertilizer","2022hc_cb6_22m","2022","all","SectBaseYr","Y","","Y","/work/EMIS/users/averstyn/WO262.1/2022_package"
"beis4","2022hc_cb6_22m","2022","all","actualMet","N","","N","/work/EMIS/users/averstyn/WO262.1/2022_package"
```

The sectorlist file controls which sectors are included in the sector merge. This file is included in the package along with the run scripts, and is located in the `$CASE/scripts` directory for each case. Within the sectorlist file, the 'mergesector' column controls which sectors are merged (Y or N). The column "mrgapproach" indicates the temporal approach used for each sector, i.e. nonroad uses the `mwdss` approach including holidays (`mwdss_Y`) while np_solvents uses `aveday` without holidays (`aveday_N`). The "mergesector" column indicates if the sector should be merged.

The merging run script will read the sectorlist file and determine which input files to provide to the SMOKE program Mrggrid for each day of the modeling period. The mapping of representative days for each day of the modeling period is specified in a `smk_merge_dates` file, defined by variable `MRGDATE_FILES` in each run script. (See note on [MRGDATE_FILES](https://github.com/CEMPD/SMOKE/wiki/Running-SMOKE-using-EPA%27s-Emissions-Modeling-Platforms/_edit#mrgdate_files) for more detail)

By default, the sector merge scripts are configured to exclude biogenics and RWC. Some CMAQ modelers may wish to include biogenic emissions in the gridded emissions files and not have CMAQ compute biogenics inline. The newest versions of CMAQ include features 
which require the RWC sector emissions to be passed into CMAQ separately. So, both the output directory and the individual filenames of the merged emissions indicate whether beis and RWC are included. By default they are both excluded so the files are output to a directory called `merged_nobeis_norwc` and each filename says `nobeis_norwc`. To run the sector merge with biogenics or RWC, set the mergesector column to `Y` for the 'beis4' and 'rwc' sectors. 

To merge in alternative biogenic emissions files, edit the sectorlist by changing the 'beis4' sector name to the sector name of your choice, and make sure your biogenic emissions files exist in the `$CASE/premerged/[sector name]` directory with filenames adhering to the file name convention used by other sectors.

Many point sectors have mergesector set to N (e.g. `ptegu`, `othpt`) because they do not have any 2-D gridded emissions. 

Fertilizer is also excluded from the sector merge by default, because ammonia emissions from fertilizer are generated within CMAQ using bidirectional flux. 

### MRGDATE_FILES
Variable `$MRGDATE_FILES` in each run script specifies date lookup table (`smk_merge_dates_YYYYMM.txt`) from which SMOKE uses to map calendar date to emission date for merging process. (Note that $MRGDATE_FILES is not necessary point to the exact date lookup file for modeling episode but to any lookup file in a same directory where the EMP's helper scripts can look for the correct lookup file for the intended episode)
Example content of a [smk_merge_dates](https://github.com/CEMPD/SMOKE/blob/master/scripts/platform/smk_dates/2022/smk_merge_dates_202208.txt):

```
    Date, aveday_N, aveday_Y,  mwdss_N,  mwdss_Y,   week_N,   week_Y,      all
20220801, 20220802, 20220802, 20220808, 20220808, 20220808, 20220808, 20220801
20220802, 20220802, 20220802, 20220809, 20220809, 20220809, 20220809, 20220802
20220803, 20220802, 20220802, 20220809, 20220809, 20220810, 20220810, 20220803
20220804, 20220802, 20220802, 20220809, 20220809, 20220811, 20220811, 20220804
20220805, 20220802, 20220802, 20220809, 20220809, 20220812, 20220812, 20220805
20220806, 20220802, 20220802, 20220813, 20220813, 20220813, 20220813, 20220806
20220807, 20220802, 20220802, 20220814, 20220814, 20220814, 20220814, 20220807
20220808, 20220802, 20220802, 20220808, 20220808, 20220808, 20220808, 20220808
20220809, 20220802, 20220802, 20220809, 20220809, 20220809, 20220809, 20220809
20220810, 20220802, 20220802, 20220809, 20220809, 20220810, 20220810, 20220810
20220811, 20220802, 20220802, 20220809, 20220809, 20220811, 20220811, 20220811
20220812, 20220802, 20220802, 20220809, 20220809, 20220812, 20220812, 20220812
20220813, 20220802, 20220802, 20220813, 20220813, 20220813, 20220813, 20220813
20220814, 20220802, 20220802, 20220814, 20220814, 20220814, 20220814, 20220814
20220815, 20220802, 20220802, 20220808, 20220808, 20220808, 20220808, 20220815
20220816, 20220802, 20220802, 20220809, 20220809, 20220809, 20220809, 20220816
20220817, 20220802, 20220802, 20220809, 20220809, 20220810, 20220810, 20220817
20220818, 20220802, 20220802, 20220809, 20220809, 20220811, 20220811, 20220818
20220819, 20220802, 20220802, 20220809, 20220809, 20220812, 20220812, 20220819
20220820, 20220802, 20220802, 20220813, 20220813, 20220813, 20220813, 20220820
20220821, 20220802, 20220802, 20220814, 20220814, 20220814, 20220814, 20220821
20220822, 20220802, 20220802, 20220808, 20220808, 20220808, 20220808, 20220822
20220823, 20220802, 20220802, 20220809, 20220809, 20220809, 20220809, 20220823
20220824, 20220802, 20220802, 20220809, 20220809, 20220810, 20220810, 20220824
20220825, 20220802, 20220802, 20220809, 20220809, 20220811, 20220811, 20220825
20220826, 20220802, 20220802, 20220809, 20220809, 20220812, 20220812, 20220826
20220827, 20220802, 20220802, 20220813, 20220813, 20220813, 20220813, 20220827
20220828, 20220802, 20220802, 20220814, 20220814, 20220814, 20220814, 20220828
20220829, 20220802, 20220802, 20220808, 20220808, 20220808, 20220808, 20220829
20220830, 20220802, 20220802, 20220809, 20220809, 20220809, 20220809, 20220830
20220831, 20220802, 20220802, 20220809, 20220809, 20220810, 20220810, 20220831
```
In this example, each calendar day in August 2022 is mapped to a day in corresponding columns aveday_N, aveday_Y, mwdss_N, mwdss_Y and so on. Descriptions of `all`, `week` `mwdss` and `aveday` are discussed in the [`L_TYPE` and `M_TYPE` section above](https://github.com/CEMPD/SMOKE/wiki/Running-SMOKE-using-EPA%27s-Emissions-Modeling-Platforms/_edit#l_type-and-m_type), whereas `_Y` and `_N` indicate special treatment for holidays in the month. There is no US holiday in August, so date values assigned to `_N` and `_Y` are identical. For example, if an emission sector is specified with `aveday` for `L_TYPE` and `M_TYPE`, its emissions will only be processed for a single day, 20220802. If `mwdss` is specified for L_TYPE` and `M_TYPE`, emissions from this sector will be processed for 4 days including: 20220808 (representative Monday), 20220809 (Tuesday, representative for all other weekdays), 20220813 (Saturday) and 20220814 (Sunday).


## Helper Scripts

[discuss scripts in the SMOKE/scripts/emf directory, log_analyzer]


Scripts | Descriptions
-- | -- 
smoke5.0/scripts/run/emf_cleanup.csh | Check for all needed environment variables. If any aren't available, print a warning message and abort
smoke5.0/scripts/run/set_months_v4.csh | Sets the months needed for a given script run and determines which months have spinup
smoke5.0/scripts/run/timetracker_v2.csh | Put date/time information about SMOKE to a file
smoke5.0/scripts/run/combine_data_v6.csh | Creates .lst files for inventory or concatenates datasets into a single dataset
smoke5.0/scripts/run/smk_run_v9.csh | Runs the SMOKE processors
smoke5.0/scripts/run/qa_run_v10.csh | Runs the SMOKE QA processors
smoke5.0/scripts/run/m3stat_chk_v6.csh | Runs m3stat on SMKMERGE output to check for NaN and negative values
smoke5.0/scripts/run/set_days_v5.csh | Sets the dates needed for a given script run and stores these days info
smoke5.0/scripts/log_analyzer/log_analyzer.py | Parses and characterizes warnings and error messages from the SMOKE logs (More details in section 9 of [info_2020ha2_package_22sep2023.txt](https://gaftp.epa.gov/Air/emismod/2020/info_2020ha2_package_22sep2023.txt)) 
smoke5.0/scripts/log_analyzer/known_messages.txt | List of known error and warning messages in SMOKE log files (More details in section 9 of [info_2020ha2_package_22sep2023.txt](https://gaftp.epa.gov/Air/emismod/2020/info_2020ha2_package_22sep2023.txt))
smoke5.0/scripts/run/duplicate_check.csh | Checks a speciation, gridding, and temporal cross-reference file for duplicates
smoke5.0/scripts/annual_report/annual_report_v2.py | Takes smkmerge state/province summaries and aggregates over them to create an annual report
smoke5.0/scripts/run/path_parser.py | Takes the path to a file and parses out the directory


[add warning on combine_data_v6.csh casting a wide net of filename pattern to to create .lst file which may include unwanted files, e.g., pthour_*]  


## How-To Guides

### Running part of a month

(Adapted from [general_for_running_other_grids.txt](https://gaftp.epa.gov/Air/emismod/2016/v1/general_for_running_other_grids.txt))

The run scripts provided in each EMP are designed to process emissions for a full calendar year. This behavior can be easily changed to process only certain months using the `RUN_MONTHS` parameter. Running SMOKE for a full month is easier to set up than running a partial month. But if met data is only available for certain dates, or if certain sectors have long run times which would be exacerbated by 
running SMOKE for more days than are needed, then you may wish to set up these scripts to run SMOKE for only part of a month.

If you want to run SMOKE for only part of a month, that can be done one of two ways:

1) Use `SPINUP_DURATION`. This is the easiest method, but will only work if the only partial month you need to run is at the beginning of your modeling period. Here, you can set `RUN_MONTHS` = the list of full months that you need, not including the partial month; and set SPINUP_DURATION = however many days you need from the end of the previous month. For example, to run SMOKE for 6/21 through 7/31, use `RUN_MONTHS` = "7" and `SPINUP_DURATION` = 10.

2) Use the run settings file (RUNSET): `$INSTALL_DIR/[CASE]/scripts/run_settings.txt`. Here, you can list the days for which you want Smkmerge/Movesmrg to *not* run. The quality assurance program m3stat must also be turned off for the days you want to skip. 

The general format for using the run settings file in this manner is: 
[sector], [grid], [program], PART4, [first day you want to skip], [last day you want to skip], N

[program] = movesmrg for onroad, smkmerge for other sectors. Also create a second line for the m3stat program. For the sector merge, set both [sector] and [program] to "mrggrid". For the onroad merge, set [sector] to the onroad sector name (e.g. onroad, onroad_ca_adj) and [program] to "mrggrid". Always use PART4 for `smkmerge/movesmrg/m3stat/mrggrid`. 

For example, to skip 1/1-1/15 for the ag sector and only run 1/16-1/31, add these two lines to run_settings.txt:
```
ag, 12US1, smkmerge, PART4, 01/01/2017, 01/15/2017, N
ag, 12US1, m3stat, PART4, 01/01/2017, 01/15/2017, N
```
With either method, `DAYS_PER_RUN = 1` is recommended for onroad SMOKE-MOVES processing for any partial month. The configuration will not work if, for example, `DAYS_PER_RUN` = 7 and the first day of your modeling period is in the middle of a 7-day block.

For sectors with representative dates, we recommend having SMOKE always generate emissions for the full month, i.e. for all representative dates in the month, rather than skipping certain representative dates. Using the above ag example, turning 1/1-1/15 off for the ptnonipm sector would result in skipping the representative dates that you need to cover the 1/16-1/31 period. Related to this, it is possible to set [sector] = "all" in `run_settings.txt` but is advised against because of the impact that would have on sectors with representative dates; you might end up skipping a representative date that you actually need. 

The afdust adjustments step does not support use of the run settings file. Instead, for afdust, do the following:
- Run the SMOKE job for full months (representative dates)
- At the bottom of the afdust adjustments job script, replace `afdust_adj_emf.csh` with `afdust_adj_emf_customdates.csh`. The customdates version of the script will automatically skip any day where there is no `METCRO2D` file. (The most common reason for wanting to run emissions for only part of a month is because met data is only available for part of a month. If you do actually have met data for the days you want to skip, then either move that met data temporarily, or just let the job run for the full month.)

### Running for a different grid

See [note from EMP 2016v1](https://gaftp.epa.gov/Air/emismod/2016/v1/general_for_running_other_grids.txt) for detail instructions

Note: Processing meteorological adjusted fugitive dust (`afdust_adj`) requires grid-specific Afdust transportable fraction (XPORTFAC) file. This file could be created either by using [EPA's provided package](https://gaftp.epa.gov/Air/emismod/2016/beta/scripts/smoke_2016beta_platform_utilities.zip) or by windowing from XPORTFAC file provided with the EMP for the 12US1 domain to target domain buy using IOAPI m3wndw tool. 

### Customizing emissions reports
By default, the run scripts run the Smkreport program, output to the `$PROJECT_ROOT/$CASE/reports/inv` directory. For sectors with annual inventories, reports are annual. For sectors with monthly inventories (e.g. nonroad), reports are monthly.

Most reports include all inventory pollutants and model species, although PM10 usually appears as zero due to a SMOKE quirk; to get PM10, sum PM2_5 and PMC in the report. For `onroad`, these reports reflect activity, not emissions, and include some double counting due to 
how SMOKE allocates activity to different processes; therefore, the reports/inv reports should not be used for the `onroad` or `onroad_ca_adj` sectors.

The following types of reports are generated. Note that not all types of reports are generated for all sectors:
  *  `*state.txt`: State totals.
  *  `*county.txt`: County totals.
  *  `*state_scc.txt`: State/SCC totals.
  *  `*county_scc.txt`: County/SCC totals.
  *  `*state_naics.txt`: State/NAICS totals.
  *  `*cell_${GRID}.txt`: Totals by grid cell.
  *  `*cell_county_${GRID}.txt`: Totals by grid cell and county.
  *  `*state_grid_${GRID}.txt`: State totals after gridding.
  *  `*srgid_${GRID}.txt`: Emissions totals at various resolutions after gridding, and also including the spatial surrogate assignment.
  *  `*pm25prof.txt`: Totals of PM2.5 at various resolutions, and also including the PM2.5 speciation profile assignment.
  *  `*vocprof.txt`: Totals of VOC at various resolutions, and also including the VOC speciation profile assignment. 
                     For sectors which are integrated and have both NONHAPVOC and VOC, or have multiple modes of VOC, there may be 
                     multiple VOC profile reports for NONHAPVOC and (no-integrate) VOC and/or for each mode.

For all sectors except those processed with SMOKE-MOVES, **`smkmerge`** generates daily county total reports in the `$PROJECT_ROOT/$CASE/reports/smkmerge` directory. These are then summed to annual by state and county, output to the `$PROJECT_ROOT/$CASE/reports/annual_report` directory. Emissions totals in the reports/annual_report directory (post-temporalization) should be within 1-2% of the totals in the reports/inv directory (pre-temporalization).

For SMOKE-MOVES sectors, the `$PROJECT_ROOT/$CASE/reports/smkmerge` directory includes daily (or weekly if DAYS_PER_RUN=7) totals by county/SCC. Scripts to aggregate these totals to monthly or annual by state, county, state/SCC, and county/SCC are provided in the SMOKE utilities zip, movesmrg_report_postproc/ directory.



## Troubleshootings

**1. Error Message "Source: Too many arguments"**

(Similar error and solution previously reported on CMAS forum: https://forum.cmascenter.org/t/source-too-many-arguments-while-running-daily-ptnonipm-script-2016v3/4129)

**_Solution_**: Check for consistency between the current shell being used in Linux (e.g., tcsh|csh; check by issuing command "echo $SHELL") and the header of emf runscript that is called at the bottom of SMOKE run script (e.g., $RUNSCRIPTS/emf/smk_ar_annual_emf.csh, which has header as #!/bin/tcsh -f; in this case, the script is using tcsh)

#### **2. Incompatible SMOKE's pre-compiled executables**
Examples of error messages: 

> `./platform_2020ha2/smoke5.0/Linux2_x86_64ifort/smkinven/error while loading shared libraries: libiomp5.so: cannot open shared object file: No such file or directory`  
 
> `Please verify that both the operating system and the processor support Intel(R) X87, CMOV, MMX, FXSAVE, SSE, SSE2, SSE3, SSSE3, SSE4_1, SSE4_2, MOVBE, POPCNT, F16C, AVX, FMA, BMI, LZCNT and AVX2 instructions.`

**_Solution_**: SMOKE and IOAPI need to be compiled for the system that they are running on. Follow [SMOKE Installation Instructions](https://github.com/CEMPD/SMOKE/wiki#smoke-installation-instructions), then modify `directory_definitions.csh` to specify the custom path `SMOKE_LOCATION` and `IOAPI_LOCATION`.

