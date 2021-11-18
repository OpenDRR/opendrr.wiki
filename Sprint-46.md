### Due by November 18, 2021

Scrums: [Nov 19](#tuesday-november-9-2021) | [Nov 16](#tuesday-november-16-2021)

## Sprint Goals:
* ~Publish DSRA on data repo~
  * translate indicators (Joost) OUT FOR TRANSLATION 
  * ~Check with Tiegan on revised data strategy (Damon, Joost)~
  * Update maps to include shakemap layers (Damon) - NOT BLOCKING - BLOCKED BY PYGEOAPI See: https://github.com/OpenDRR/opendrr-api/issues/144
* Finalize views & support edits/revisions (Will)
  * PSRA indicator revisions (Will)
  * Update FGP datasets, waiting on: NO LONGER WAITING ON THIS, WILL SEND PHYSICAL EXPOSURE
    * Phil to do QA/QC on Social Fabric layer based on Damon's issue #22 - Damon to update status.
* Publish FGP records (Joost)
  * [x] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure
    * [x] Social Fabric
    * [ ] Multi-Hazard
    * [ ] PSRA
    * [ ] DSRA
  * [ ] Review revised FGP data layers (Murray, Phil, Tiegan, Joost, Will)
    * [ ] Physical Exposure
    * [ ] Social Fabric
    * [ ] Multi-Hazard
    * [ ] PSRA
    * [ ] DSRA
  * [x] Prep indicator tables for FGP documentation resources (Phil (NHSL), Tiegan (PSRA,DSRA), Joost)
  * [ ] Fitness for purpose statement (Phil) DRAFT for Murray & Tiegan [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Disclaimer (Phil) [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Prep legend files (MXD's) for FGP data [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Fabric
    * [ ] Multi-Hazard
    * [ ] PSRA
    * [ ] DSRA
* Final run of the national model (PSRA) (Tiegan) - in progress
* OpenDRR API pipeline tweaking
    * GitHub Actions for CI (Anthony)
    * Pipeline optimization (Anthony)
    * Migrate from Backblaze to S3 (Anthony, 50% complete?)
* Automatic milestones (Anthony) - almost done
* Draft of CanSRM1 technical document (Tiegan)
* Pathways Paper:
  * Architecture (Drew, Will)
  * Requirements (Joost)
  * Lessons learned (Anthony)
  * Future developments (Anthony)
* Geopackage GitHub Action for NHSL & DSRA repos (Damon)
* Website copy for RiskProfiler (Phil)
* Review Physical Exposure Paper (Will)
* ~CI/CD scripts (Actions) for checking links in GitHub Pages (Damon)~

## Demos:
* Shakemap (Damon)
* ~GitHub Actions (Damon)~

PLANNING NOTES:

* DSRA 
  - speak with Tiegan on map views required for FGP and then work with Carol to generate the MXD's
  - we should think about how this will be organized on FGP

***

## Scrum Notes:

### Tuesday, November 9, 2021

Anthony:
- looking into boundary repo LFS data bandwidth issue

Drew:
- bug with adding economic region fields in PSRA datasets
- looking at coordinates mapping issue for shake-up layers

Damon:
- working on GitHub actions for generating GPKG’s
- looking at visualization strategies for shake maps

Will:
- working on the PSRA regions
- working on HAZUS
- working with Damon on GPKG generation

Joost:
- prep configuration for additional DRSA layers
- update developer samples on Postman
- administration

### Tuesday, November 16, 2021

Damon:
- working GitHub actions for check links, geopackages, bug fixes
- paperwork

Anthony:
- today work on automatic repo compression
- will work with Damon on coordinating

Joost:
- administration
- DSRA metadata
- PR reviews

Will:
- working on PSRA updates
- working on spreadsheet for PSRA
- new views for PSRA
