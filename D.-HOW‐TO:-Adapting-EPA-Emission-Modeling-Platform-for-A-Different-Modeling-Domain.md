In this HOW-TO, we will adapt the [EPA 2022v2 Emission Modeling Platform (EMP 2022v2)](https://github.com/CEMPD/SMOKE/wiki/A.1.-EPA-2022v2-Emission-Modeling-Platform) for modeling domain stemmed from the [Long Island Sound Tropospheric Ozone Study (LISTOS)](https://www-f.nescaum.org/documents/listos). This 12LISTOS domain is the same domain used in [SMOKE Example Case](https://github.com/CEMPD/SMOKE-ExampleCase-v2). We will discuss the processing for Residential Wood Combustion (rwc) sector as an example case.

# D.1. General Approach

1. [Obtaining 2022v2 EMP packages](https://github.com/CEMPD/SMOKE/wiki/A.1.-EPA-2022v2-Emission-Modeling-Platform#obtaining-2022v2-emp-packages)

2. Modify/Create `directory_definitions.csh` for target domain (12LISTOS)
Follow [Customizing EMP setups for new system](https://github.com/CEMPD/SMOKE/wiki/A.-Overall-Instructions-on-Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms#customizing-emp-setups-for-new-system) instructions for updating relevant settings. 

Here is [example of `directory_definitions.csh`](https://github.com/CEMPD/SMOKE/blob/master/scripts/platform/utils/smkscript/examples/directory_definitions.csh). In this example script, there are serval notable updates:
- `INSTALL_DIR` was set to absolute path of master-level directory where all input data for 12LISTOS domain will reside
- `SMOKE_LOCATION` and `IOAPI_LOCATION` were set to locally compiled version of SMOKE and IOAPI
- `REGION` was set to "LISTOS 12 km"
- `REGION_ABBREV` was set to "12LISTOS"
- `REGION_IOAPI_GRIDNAME` was set to "12LISTOS". Note that `GRIDDESC` should contains grid parameters for this 12LISTOS domain

Other settings could be kept unchanged. Optionally, values for `OUT_ROOT` and `IMD_ROOT` could be set to directory that could hold large output dataset. Settings relate to `EMF_*` are specific to EPA's EMP system and could be ignored by none EPA-users

The `directory_definitions.csh` typically should be placed inside `CASESCRIPTS`. However, it could be placed anywhere as long as it could be located by EMP runscripts

3. Copying/Moving relevant auxiliary inputs data (`GE_DAT`) from `2022v2 EMP` directory to `12LISTOS` directory
Under `INSTALL_DIR`, create `ge_dat` directory in corresponding to setting of `GE_DAT` in `directory_definitions.csh`. While it is not necessary, we recommend copying all data inside `ge_dat` directory of the 2022v2 EMP package to the newly created `ge_dat` of 12LISTOS.

4. Preparing inventory input files for 12LISTOS domain
[Optional] To reduce computational resource, inventory input files of 2022v2 EMP could be extracted for a target domain (12LISTOS in this case) using [`smkextract`](https://github.com/CEMPD/SMOKE/blob/master/scripts/platform/utils/smkextract/README.md) utility.

Emission inventory input file for RWC should be placed under directory path specified by `CASEINPUTS` (e.g., `rwc_2022v2_platform_EPA_09apr2025_nf_v1_12LISTOS.csv`). This input file could be created either by copying directly from `2022v2 EMP` package or from using `smkextract` utility.

5. Creating/Modifying EMP runscript for RWC
Runscript for RWC should be placed under `CASESCRIPTS/nonpoint`. We recommend adapting the corresponding RWC's runscript from `2022v2 EMP` (e.g. [Annual_rwc_12US1_2022he_cb6_22m.csh](https://github.com/CEMPD/SMOKE/blob/master/scripts/platform/utils/smkscript/examples/Annual_rwc_12US1_2022he_cb6_22m.csh) for `12LISTOS`. 

[smkscript](https://github.com/CEMPD/SMOKE/tree/master/scripts/platform/utils/smkscript) utility helps facilitate this adaptation.

# D.2. Deep Dive Into Example Run Script

Let's take a dive into an example run script [Annual_rwc_2022he_cb6_22m_12LISTOS.csh](https://github.com/CEMPD/SMOKE/blob/master/scripts/platform/utils/smkscript/examples/Annual_rwc_2022he_cb6_22m_12LISTOS.csh) to examine its content and where relevant modification could be made:

## **Sector Name**

`setenv SECTOR "rwc"`: $SECTOR could take any name but it should be kept consistent in other settings such as [run_settings.txt](https://github.com/CEMPD/SMOKE/wiki/A.-Overall-Instructions-on-Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms#run_settingstxt) and [sectorlist](https://github.com/CEMPD/SMOKE/wiki/A.-Overall-Instructions-on-Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms#sectorlist)



**Getting general settings from `directory_definitions.csh`**

`source /proj/ie/proj/SMOKE/htran/12LISTOS/2022he_cb6_22m/scripts/directory_definitions.csh`

This `directory_definitions.csh` should be identical to the one created in [General Approach](https://github.com/CEMPD/SMOKE/wiki/D.-HOW%E2%80%90TO%3A-Adapting-EPA-Emission-Modeling-Platform-for-A-Different-Modeling-Domain/_edit#d1-general-approach) above



## **Spatial Gridding Surrogates**

```
setenv SRGDESC "${GE_DAT}/gridding/srgdesc_CONUS12_2022v2_04apr2025_12sep2025_v2.txt" 
setenv AGREF "${GE_DAT}/gridding/agref_us_2020platform_13aug2025_nf_v8.txt" 
setenv SRGPRO "${GE_DAT}/gridding/surrogates/CONUS12_2022v2_04apr2025/USA_100_NOFILL.txt" 
```

These settings dictate how SMOKE apply spatial surrogates to aggregate county-level emission inputs to target model grid cell. Refer to [SMOKE User Manual](https://www.cmascenter.org/smoke/documentation/5.2/html/ch06s04.html) for descriptions of Surrogate Designation (`SRGDESC`), Gridding corss-reference (`AGREF`) and Spatial surrogate files (`SRGPRO`). Note that there is only one spatial surrogate file specified for `SRGPRO`. Other helper scripts in EMP will use `SRGPRO` to deduce the `SRGPRO_PATH` which is then combine with surrogate file names defined in `SRGDESC` to allocate all relevant spatial surrogate files

Also note that case study, spatial surrogate files developed for 12US1 domain are directly applied for 12LISTOS domain, omitting the step of generating spatial surrogates specific to 12LISTOS domain. This is because 12LISTOS (inner) domain is a subset of 12US1 (outer) with its grid corners perfectly aligned with grid corners of 12US1. SMOKE core Gridmat is smart enough to apply the spatial surrogates of outer to inner domains when such conditions are met. Otherwise, spatial surrogates specific to target domain are required.

    
## **Temporal Allocation**

```
## Inputs for all sectors
...
setenv ATREF "${GE_DAT}/temporal/tref_general_2022platform_09oct2024_v1"
setenv PTREF "${GE_DAT}/temporal/tref_general_2022platform_31may2025_nf_v4"
setenv MTREF "${GE_DAT}/temporal/mtref_onroad_MOVES_2017NEI_03sep2020_v1"
setenv MTREF_1 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month01_04apr2025_v0"
setenv MTREF_12 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month12_04apr2025_v0"
setenv MTREF_5 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month05_04apr2025_v0"
setenv MTREF_9 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month09_04apr2025_v0"
setenv MTREF_2 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month02_04apr2025_v0"
setenv MTREF_3 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month03_04apr2025_v0"
setenv MTREF_4 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month04_04apr2025_v0"
setenv MTREF_6 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month06_04apr2025_v0"
setenv MTREF_10 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month10_04apr2025_v0"
setenv MTREF_11 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month11_04apr2025_v0"
setenv MTREF_8 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month08_04apr2025_v0"
setenv MTREF_7 "${GE_DAT}/temporal/mtref_2022v2_onroad_MOVES_month07_04apr2025_v0"
#
setenv MTPRO_MONTHLY "${GE_DAT}/temporal/tpro_monthly_general_2022platform_13jun2024_nf_v1"
setenv ATPRO_MONTHLY "${GE_DAT}/temporal/tpro_monthly_general_2022platform_13jun2024_nf_v1"
setenv ATPRO_WEEKLY "${GE_DAT}/temporal/tpro_weekly_general_2022platform_26nov2024_v1"
setenv ATPRO_HOURLY "${GE_DAT}/temporal/tpro_hourly_general_2022platform_26nov2024_v1"
setenv PTPRO_WEEKLY "${GE_DAT}/temporal/tpro_weekly_general_2022platform_26nov2024_v1"
setenv PTPRO_MONTHLY "${GE_DAT}/temporal/tpro_monthly_general_2022platform_13jun2024_nf_v1"
setenv PTPRO_HOURLY "${GE_DAT}/temporal/tpro_hourly_general_2022platform_26nov2024_v1"
setenv MTPRO_WEEKLY "${GE_DAT}/temporal/mtpro_weekly_onroad_MOVES_2022v2_04apr2025_v0"
setenv MTPRO_HOURLY "${GE_DAT}/temporal/mtpro_hourly_onroad_MOVES_2022v2_01apr2025_v0"
setenv ATPRO_HOURLY_NCF "${GE_DAT}/temporal/Gentpro_TPRO_HOUR_HOURLY_BASH_NH3.agNH3_bash_2022m_12US1.ncf"
setenv ATPRO_DAILY "${GE_DAT}/temporal/atpro_daily_Gentpro_RWC_2022hc_19jun2024_nf_v1"
```

Refer to [SMOKE User Manual](https://www.cmascenter.org/smoke/documentation/5.2/html/ch06s03.html) for description of Temporal cross-reference file (TREF) and Temporal Profile files (TPRO). 

Note that in EMP runscripts and as shown in this example, TREF and TPRO and all source type including nonpoint (ATREF, ATPRO), point (PTREF, PTRO) and mobile/onroad (MTREF and MTPRO) could be listed in a same runscript. Upon execution, the EMP's helper scripts will determine source type from input emission files and select the corresponding TREF and TPRO settings (i.e., ATREF and ATPRO for **rwc** in this example).

In this example script, under `## Inputs specific to this sector and/or job`, there are second appearances of ATREF and ATPRO settings:

```
## Inputs specific to this sector and/or job
...
setenv ATREF "${GE_DAT}/temporal/atref_2020platform_rwc_10apr2025_nf_v4" # VALID PATH ; DUPLICATED SETTING
setenv ATPRO_MONTHLY "${GE_DAT}/temporal/atpro_monthly_Gentpro_RWC_2022hc_19jun2024_nf_v1" # VALID PATH ; DUPLICATED SETTING
```

Note how [smkscript](https://github.com/CEMPD/SMOKE/tree/master/scripts/platform/utils/smkscript) utility gave warning on "DUPLICATED SETTING" on these second appearances. These second appearances of ATREF and ATPRO overwrite values from their first appearances, and their setting values are considered as final values in subsequent processing steps. Analogously, if there are third appearances of ATREF and ATPRO in later part of EMP runscript, their values will overwrite all values in earlier appearances. 


## **Speciation Allocation**

```
# Speciation Profile Cross-reference
setenv GSCNV "${GE_DAT}/speciation/gscnv_SPECIATE_5_3_fromS2S_20230911_16jun2025_v1.txt" # VALID PATH
setenv GSREFTMP_X1A "${GE_DAT}/speciation/gsref_minnesota_metals_05dec2017_v0.txt" # VALID PATH
setenv GSREFTMP_X5B "${GE_DAT}/speciation/gsref_hg_2017platform_geothermal_06apr2020_v0.txt" # VALID PATH
setenv GSREF_SUMMER "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_nostarts_summer_15apr2025_v0.txt" # VALID PATH
setenv GSREF_WINTER "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_nostarts_winter_15apr2025_v0.txt" # VALID PATH
setenv GSREFTMP_A "${GE_DAT}/speciation/gsref_static_cap_pf4_2014v1_platform_23jan2017_v0.txt" # VALID PATH
setenv GSREFTMP_C "${GE_DAT}/speciation/gsref_static_nox_hono_pf4_2014v1_platform_04jan2024_nf_v4.txt" # VALID PATH
setenv GSREFTMP_B "${GE_DAT}/speciation/gsref_sulf__2014v1_platform_23jan2017_v0.txt" # VALID PATH
setenv GSREFTMP_E "${GE_DAT}/speciation/gsref_pm25_2022platform_04jun2025_v4.txt" # VALID PATH
setenv GSREFTMP_F "${GE_DAT}/speciation/gsref_voc_2022platform_16jun2025_v3.txt" # VALID PATH
setenv GSREFTMP_H "${GE_DAT}/speciation/gsref_nonhapvoc_2022platform_10apr2025_nf_v2.txt" # VALID PATH
setenv GSREFTMP_X1 "${GE_DAT}/speciation/gsref_metals_chromium_stationary_2014v1_platform_17jan2017_v0.txt" # VALID PATH
setenv GSREFTMP_X4 "${GE_DAT}/speciation/gsref_dieselpm_2014v1_platform_15apr2020_nf_v2.txt" # VALID PATH
setenv GSREFTMP_X5 "${GE_DAT}/speciation/gsref_hg_2017_2021_platforms_02jun2025_nf_v6.txt" # VALID PATH
setenv GSREFTMP_H1 "${GE_DAT}/speciation/gsref_nonhapvoc_2022hd_oilgas_basin_specific_ramboll_16apr2025_v0.txt" # VALID PATH
setenv GSREFTMP_F1 "${GE_DAT}/speciation/gsref_voc_2022hd_oilgas_basin_specific_ramboll_16apr2025_v0.txt" # VALID PATH
setenv GSREFTMP_H2 "${GE_DAT}/speciation/gsref_nonhapvoc_2022hd_oilgas_combo_ERG_16apr2025_v0.txt" # VALID PATH
setenv GSREFTMP_F2 "${GE_DAT}/speciation/gsref_voc_2022hd_oilgas_combo_ERG_16apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_1 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m1_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_2 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m2_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_4 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m4_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_3 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m3_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_5 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m5_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_6 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m6_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_7 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m7_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_8 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m8_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_9 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m9_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_10 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m10_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_11 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m11_21apr2025_v0.txt" # VALID PATH
setenv GSREF_STARTS_12 "${GE_DAT}/speciation/gsref_MOVES5_custom_speciation_2022hd_all_starts_m12_21apr2025_v0.txt" # VALID PATH
# Speciation Profiles Definitions with Split Factors
setenv GSPROTMP_A "${GE_DAT}/speciation/gspro_static_cmaq_21feb2012_v13.txt" # VALID PATH
setenv GSPROTMP_C "${GE_DAT}/speciation/gspro_PM2_5_AE6_Spec_5_3_S2S_20230911_01nov2023_v0.txt" # VALID PATH
setenv GSPROTMP_B "${GE_DAT}/speciation/gspro_sulf_29jun2007_v1.txt" # VALID PATH
setenv GSPROTMP_D "${GE_DAT}/speciation/gspro_CB6R3_AE7_nointegrate_Spec_5_3_S2S_20230911_01nov2023_nf_v1.txt" # VALID PATH
setenv GSPROTMP_E "${GE_DAT}/speciation/gspro_CB6R3_AE7_integrate_Spec_5_3_S2S_20230911_01nov2023_v1.txt" # VALID PATH
setenv GSPROTMP_I "${GE_DAT}/speciation/gspro_speciated_voc_cb6cmaq_21jul2017_v1.txt" # VALID PATH
setenv GSPROTMP_G "${GE_DAT}/speciation/gspro_nox_hono_pf4_06aug2008_v0.txt" # VALID PATH
setenv GSPROTMP_F "${GE_DAT}/speciation/gspro_haps_2022platform_03jun2024_v0.txt" # VALID PATH
setenv GSPROTMP_M "${GE_DAT}/speciation/gspro_NMOG_HAPs_only_22dec2022_v1.txt" # VALID PATH
setenv GSPROTMP_E1 "${GE_DAT}/speciation/gspro_CB6R3_AE7_integrate_tracer_Spec_5_3_S2S_20230911_01nov2023_v0.txt" # VALID PATH
setenv GSPROTMP_X1 "${GE_DAT}/speciation/gspro_hapmetals_05dec2017_nf_v2.txt" # VALID PATH
setenv GSPROTMP_X2 "${GE_DAT}/speciation/gspro_chromium_05dec2017_nf_v2.txt" # VALID PATH
setenv GSPROTMP_X3 "${GE_DAT}/speciation/gspro_hg_2017platform_16apr2020_nf_v1.txt" # VALID PATH
setenv GSPROTMP_X4 "${GE_DAT}/speciation/gspro_pahs_2014v1_nata_16jul2024_v1.txt" # VALID PATH
setenv GSPROTMP_X5 "${GE_DAT}/speciation/gspro_diesel_pm_2014v1_nata_21oct2016_nf_v1.txt" # VALID PATH
setenv GSPROTMP_D1 "${GE_DAT}/speciation/gspro_CB6R3_AE7_criteria_tracer_Spec_5_3_S2S_20230911_01nov2023_v1.txt" # VALID PATH
```

Refer to [SMOKE User Manual](https://www.cmascenter.org/smoke/documentation/5.2/html/ch06s05.html) for description of pollutant-to-pollutant conversion files (GSCNV), speciation cross-reference file (GSPRO) and speciation profile file (GSPRO).

Note how this example runscript has multiple settings of GSREF* and GSPRO*. Upon execution, EMP's helper script will concatenate all setting of GSREF and GSPRO and created a combined set of GSREF and GSPRO under `$GE_DAT/speciation/$CASE` (e.g., `/proj/ie/proj/SMOKE/htran/12LISTOS/ge_dat/speciation/2022he_cb6_22m/gsref_rwc_cmaq_cb6ae7_2022he_cb6_22m_16apr2025.txt` and `/proj/ie/proj/SMOKE/htran/12LISTOS/ge_dat/speciation/2022he_cb6_22m/gspro_rwc_cmaq_cb6ae7_2022he_cb6_22m_03jun2024.txt`). These combined GSREF and GSPRO are then applied in Spcmat program for speciation allocations. Note that the location `$GE_DAT/speciation` was deduced by EMP's helper script from settings of GSREF* and GSPRO* and could be different from this example depending how GSREF* and GSPRO* are specified in the runscript.

While not shown in this example run script, in situation where modified speciation allocations need to be applied specific source classification code (`SCC`) and/or region (`region_cd`, aka. `FIPS` code), our recommended approach is one of the following alternative methods:

(i) Locate existing settings for the target `SCC` and `region_cd` in GSREF* and GSPRO*, then make modifications accordingly

(ii) If the target SCC representing a new emission source which does not have existing settings, new entries of GSREF and GSPRO (e.g., `setenv GSREFTMP_Z "${GE_DAT}/speciation/gsref_new_rwc_sources_north_carolina_v0.txt"` and `setenv GSPROTMP_Z "${GE_DAT}/speciation/gspro_new_rwc_sources_north_carolina_v0.txt"`) with appropriate setting values and format could be added to the run script

(iii) Run the runscript once to get the combine GSREF and GSPRO, then modify the combined GSREF and GSPRO as needed. After that, replace all GSREF* and GSPRO* settings in the runscript with the combined ones and execute the runscript again.

