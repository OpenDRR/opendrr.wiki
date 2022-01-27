### Due by January 27, 2022

Scrums: [Jan 18](#tuesday-january-18-2022) | [Jan 20](#thursday-january-20-2022) | [Jan 25](#tuesday-january-25-2022)

## Sprint Goals:
* Finalize views & support edits/revisions (Will)
  * PSRA indicator revisions - 95% done, waiting on input from Tiegan (Will)
    * Damon to start on the GPKG generation via GitHub Actions
  * Phil to do QA/QC on Social Fabric layer based on Damon's issue #22 - Damon to update status.
* Publish FGP records (Joost)
  * [x] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure
    * [x] Social Fabric
    * ~[ ] Multi-Hazard~
    * [ ] PSRA
    * [ ] DSRA
  * [ ] Review revised FGP data layers (Murray, Phil, Tiegan, Joost, Will)
    * [ ] Physical Exposure
    * [ ] Social Fabric
    * ~[ ] Multi-Hazard~
    * [ ] PSRA
    * [ ] DSRA
  * [x] Prep indicator tables for FGP documentation resources (Phil (NHSL), Tiegan (PSRA,DSRA), Joost)
  * [ ] Fitness for purpose statement (Phil) DRAFT for Murray & Tiegan [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Disclaimer (Phil)
  * [x] Prep legend files (MXD's) for FGP data [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Fabric
    * ~[ ] Multi-Hazard~
    * [ ] PSRA
    * [ ] DSRA
* Final run of the national model (PSRA) (Tiegan) - in progress - just missing parts of BC, document out for review.
  * Will to review documentation (Open file)
* OpenDRR API pipeline tweaking
    * GitHub Actions for CI (Anthony)
    * Pipeline optimization (Anthony)
* Pathways Paper:
  * Architecture (Drew, Will)
  * Requirements (Joost)
  * Lessons learned (Anthony)
  * Future developments (Anthony)
* Website copy for RiskProfiler (Phil)
* Shakemap Viz
  * Update maps to include shakemap layers (Damon) - NOT BLOCKING - BLOCKED BY PYGEOAPI [See issue](https://github.com/OpenDRR/opendrr-api/issues/144)
  * Discuss with Tiegan on map views required for FGP and then work with Carol to generate the MXD's (Joost, Will, Damon, Carol) [See issue](https://github.com/OpenDRR/downloads/issues/14)
* Security Documentation (Joost)
* DSRA Dashboards in Kibana (Drew)
* pygeoapi configuration automation (Joost, Anthony) [See issue](https://github.com/OpenDRR/opendrr-api/issues/73)
* info-viz updates (Damon)
* Get RiskProfiler code base into repo (Damon, Anthony, Joost)
* PR for DSRA and PSRA repos (Will, Drew)

## Demos:
* info-viz (Damon)
* Kibana viz (Drew)
* Compression (Anthony)

***

## Scrum Notes:

### Tuesday, January 18, 2022

Anthony:

* Working with Arash PyGeoAPI HTTPS issue 
* No blocks 

Damon:

* Working on PR for earthquake scenario GPKG’s
* Continuing with info-viz refactoring
* GitHub actions for PSRA datasets

Drew:

* Tiegans paper review
* Pathways paper
* Initiating setup of Kibana for Tiegan

Will:

* Working on PR preparation
* Pathways paper
* Waiting on Canada2SRM paper from Tiegan review


### Thursday, January 20, 2022

Anthony:

* working with Arash on GUnicorn HTTPS for PyGeoAPI
* review big kahuna PR for Drew and Will
    * will be submitting a new branch with rebase

Damon:

* GitHub action for PSRA completed, ready for testing
* REACT work continuing
* Reviewing PR for additional earthquake scenarios

Drew:

* reviewing Tiegan’s paper
* will look at big kahuna PR
* pathways paper

Will:

* looking at Carols hex bin issue
    * found some issues with GPKG in Arc toolchain, will look at this next week
* SRM paper review starting today
