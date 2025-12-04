In this HOW-TO, we will adapt the [EPA 2022v2 Emission Modeling Platform (EMP 2022v2)](https://github.com/CEMPD/SMOKE/wiki/A.1.-EPA-2022v2-Emission-Modeling-Platform) for modeling domain stemmed from the [Long Island Sound Tropospheric Ozone Study (LISTOS)](https://www-f.nescaum.org/documents/listos). This 12LISTOS domain is the same domain used in [SMOKE Example Case](https://github.com/CEMPD/SMOKE-ExampleCase-v2). We will discuss the processing for Residential Wood Combustion (rwc) sector as an example case.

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

Let's take a dive into an example run script [Annual_rwc_2022he_cb6_22m_12LISTOS.csh](https://github.com/CEMPD/SMOKE/blob/master/scripts/platform/utils/smkscript/examples/Annual_rwc_2022he_cb6_22m_12LISTOS.csh) to examine its content and where relevant modification could be made:

5.1. Sector Name

`setenv SECTOR "rwc"`: $SECTOR could take any name but it should be kept consistent in other settings such as [run_settings.txt](https://github.com/CEMPD/SMOKE/wiki/A.-Overall-Instructions-on-Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms#run_settingstxt) and [sectorlist](https://github.com/CEMPD/SMOKE/wiki/A.-Overall-Instructions-on-Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms#sectorlist)

5.2. Getting general settings from `directory_definitions.csh`

`source /proj/ie/proj/SMOKE/htran/12LISTOS/2022he_cb6_22m/scripts/directory_definitions.csh`: this `directory_definitions.csh` should be identical to the one created in Step #2 above

5.3. Spatial Gridding Surrogates

```
setenv SRGDESC "${GE_DAT}/gridding/srgdesc_CONUS12_2022v2_04apr2025_12sep2025_v2.txt" 
setenv AGREF "${GE_DAT}/gridding/agref_us_2020platform_13aug2025_nf_v8.txt" 
setenv SRGPRO "${GE_DAT}/gridding/surrogates/CONUS12_2022v2_04apr2025/USA_100_NOFILL.txt" 
```

These settings dictate how SMOKE apply spatial surrogates to aggregate county-level emission inputs to target model grid cell. Refer to [SMOKE User Manual](https://www.cmascenter.org/smoke/documentation/5.2/html/ch06s04.html) for descriptions of Surrogate Designation (`SRGDESC`), Gridding corss-reference (`AGREF`) and Spatial surrogate files (`SRGPRO`). Note that there is only one spatial surrogate file specified for `SRGPRO`. Other helper scripts in EMP will use `SRGPRO` to deduce the `SRGPRO_PATH` which is then combine with surrogate file names defined in `SRGDESC` to allocate all relevant spatial surrogate files

Also note that case study, spatial surrogate files developed for 12US1 domain are directly applied for 12LISTOS domain, omitting the step of generating spatial surrogates specific to 12LISTOS domain. This is because 12LISTOS (inner) domain is a subset of 12US1 (outer) with its grid corners perfectly aligned with grid corners of 12US1. SMOKE core Gridmat is smart enough to apply the spatial surrogates of outer to inner domains when such conditions are met. Otherwise, spatial surrogates specific to target domain are required.

    





