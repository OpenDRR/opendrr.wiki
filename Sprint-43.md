### Due by October 12, 2021

Scrums: [Sep 28](#tuesday-september-28-2021) | [Oct 5](#tuesday-october-5-2021)

## Sprint Goals:
* Finalize views & support edits/revisions (Will)
  * PSRA indicator revisions (Will)
  * ~QA/QC for DSRA indicators (Will w/ Tiegan)~
       * https://github.com/OpenDRR/opendrr-data-store/issues/54
  * Update FGP datasets, waiting on:
    * Joost to send Will translations
    * Phil to do QA/QC on Social layer based on Damon's issue #22
* Publish FGP records (Joost)
  * [x] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure - waiting on updates before pushing changes to Charles at FGP
    * [x] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
  * [ ] Review revised FGP data layers (Murray, Phil, Tiegan, Joost, Will)
    * [ ] Physical Exposure
    * [ ] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
  * [x] Prep indicator tables (next to final) for FGP documentation resources (Murray, Phil, Joost)
  * [ ] Fitness for purpose statement (Phil) DRAFT for Murray & Tiegan [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Disclaimer (Phil) [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Prep legend files (MXD's) for FGP data (Phil) [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
* Final run of the national model (PSRA) (Tiegan) - in progress
* Draft Exposure OpenFile, discussion and validation sections (Phil) - almost done, final review next week
* OpenDRR API pipeline tweaking (Anthony's backlog) > Sprint 44
    * Flexible CSV header loading and verification (Anthony, Drew, 50% complete?) [Issue model-factory#53](https://github.com/OpenDRR/model-factory/issues/53)
    * GitHub Actions for CI (Anthony)
    * Pipeline optimization (Anthony)
    * Migrate from Backblaze to S3 (Anthony, 50% complete?)
* Automatic milestones (Anthony) - some progress
* View attributes in map preview on data repo (Damon, Joost) > Done, waiting on feedback
* ~Finalizing index names (Drew, Will)~
* Draft of CanSRM1 technical document (Tiegan)

## Demos:
* Pipeline optimization overview (Anthony) > Sprint 44
* ~DSRA attribute demo (Damon)~
* ~pygeoapi on Staging with developer portal (Joost)~
* ~GitHub Actions for pushing pygeoapi image to Docker Hub and GitHub Container Registry (ghcr.io) (Anthony)~

***

## Scrum Notes:

### Tuesday, September 28, 2021
* Will: 
  * DSRA - some more minor edits, added placeholder for new indicator 'MMI', added extra level of aggregation at CSD level
  * PSRA - finished creating new indicator Seismic Risk Index, still testing/reviewing pulling in new PSRA runs into the stack for eastern provinces
* Damon: 
  * Finished adding map attributes to all NHSL maps, waiting on feedback for final formatting
  * Working on DSRA maps
* Anthony:
  * To work on assigned issues at OpenDRR/opendrr-api

### Tuesday, October 5, 2021
