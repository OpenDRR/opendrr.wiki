### Due by January 27, 2022

Scrums: [Jan 18](#tuesday-january-18-2022) | [Jan 20](#thursday-january-20-2022) | [Jan 25](#tuesday-january-25-2022)

## Sprint Goals:
* Finalize views & support edits/revisions (Will)
  * PSRA indicator revisions - 95% done, waiting on input from Tiegan (Will) - still waiting on Lower Mainland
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
  * ~Will to review documentation (Open file)~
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
* DSRA Dashboards in Kibana (Drew) - 1/3 done
* pygeoapi configuration automation (Joost, Anthony) [See issue](https://github.com/OpenDRR/opendrr-api/issues/73)
* ~info-viz updates (Damon)~
* Get RiskProfiler code base into repo (Damon, Anthony, Joost)
* ~PR for DSRA and PSRA repos (Will, Drew)~
  * ~changed to address bug in earthquake-scenarios repo additions (Drew, Will, Anthony)~
* in stack build pull from versioned release assets (Drew, Anthony)
* UML documentation for NHSL and earthquake-scenarios (Damon)

## Demos:
* ~info-viz (Damon)~
* ~Kibana viz (Drew)~
* ~Compression (Anthony)~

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

### Tuesday, January 25, 2022

Will:

* working with Drew on sorting out the new bug in eq-scenarios
* started new model-factory/opendrr-api branch to test social_fabric updates
* released new version of boundaries with fixes to the hexbin geopackages
* tested locally to script pre-agg shakemap  (avg, min, max PGA) values in hexbin geometry. 

Anthony:

* Communicated with Phil Evans regarding our need for a full WordPress backup, and Phil suggests that it may make more sense that he pushes to a git repo.
  * Interesting idea (which I didn't even think of), probably closest to his original source
  * For better or for worse, I told Phil not to rush, suggesting that we don't need it until early February
* Learned how to automatically move GitHub notifications to a dedicated folder in Outlook; will do more testing, document it and share it with the team.
* To put our GitHub LFS usage stats on an internal ("confidential") wiki page (thanks Joost for the screenshots!)
* To work on compressing repos and reducing GitHub LFS bandwidth usage.

Damon:

* I'm chasing one (hopefully) final bug in info-viz, everything is now working and generating files for the new earthquake scenarios

Joost:

* Security documentation
* W3C work


Drew:

* I'm working on getting the fresh ES indices into the staging API. A new bug was introduced when the new scenarios were added to the earthquake-scenarios repo that's causing the stack build to fail
