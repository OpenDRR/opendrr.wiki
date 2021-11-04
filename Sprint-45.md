### Due by November 4, 2021

Scrums: [Oct 26](#tuesday-october-26-2021) | [Oct 28](#thursday-october-28-2021) | [Nov 2](#tuesday-november-2-2021) 

## Sprint Goals:
* Publish DSRA on data repo
  * ~generate revised GPKG's (Will)~
  * translate indicators (Joost)
  * ~provide CSV for indicators (Will, Damon)~
  * ~update DSRA layers in ES: CSD (Will, Drew)~
  * update DSRA layers in ES: Shake Map (Will, Drew)
* Finalize views & support edits/revisions (Will)
  * PSRA indicator revisions (Will)
  * Update FGP datasets, waiting on:
    * Phil to do QA/QC on Social "Vulnerability" layer based on Damon's issue #22
* Publish FGP records (Joost)
  * [x] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure
    * [x] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
    * [ ] DSRA
  * [ ] Review revised FGP data layers (Murray, Phil, Tiegan, Joost, Will)
    * [ ] Physical Exposure
    * [ ] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
    * [ ] DSRA
  * [x] Prep indicator tables for FGP documentation resources (Phil (NHSL), Tiegan (PSRA,DSRA), Joost)
  * [ ] Fitness for purpose statement (Phil) DRAFT for Murray & Tiegan [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Disclaimer (Phil) [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Prep legend files (MXD's) for FGP data [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
    * [ ] DSRA
* Final run of the national model (PSRA) (Tiegan) - in progress
* Draft Exposure OpenFile, discussion and validation sections (Phil) - almost done, final review next week
* OpenDRR API pipeline tweaking
    * GitHub Actions for CI (Anthony)
    * Pipeline optimization (Anthony)
    * Migrate from Backblaze to S3 (Anthony, 50% complete?)
* Automatic milestones (Anthony) - almost done
* Draft of CanSRM1 technical document (Tiegan)
* ~Migrating GitHub pages to source repo (Damon) NHSL is almost done, DSRA next~
* Pathways Paper:
  * Architecture (Drew, Will)
  * Requirements (Joost)
  * Lessons learned (Anthony)
  * Future developments (Anthony)

## Demos:
* DSRA downloads (Damon, Joost)
* NHSL repo enhancements (Damon)


***

## Scrum Notes:

### Tuesday, October 26, 2021
* Drew 
  - Working on scripts to add region field to agg losses and agg curves.
  - CSD aggregations coming soon
* Will 
  - Finished generating new gpkg for updated physical exposure, updated physical exposure attributes xlsx.
    * Generate new gpkg for finished earthquake scenarios and create the attributes xlsx.
    * Continue psra updates
* Damon 
  - Finishing github action for nhsl repo
  - Starting work on DSRA repo
   - Working on mandatory courses
* Anthony 
  - Working on pipeline optimization with [python-env#4 (update OS image)](https://github.com/OpenDRR/python-env/pull/4), [opendrr-api#137 (PyPy)](https://github.com/OpenDRR/opendrr-api/issues/137) and [opendrr-api#138 (replace LIMIT/OFFSET with cursor)](https://github.com/OpenDRR/opendrr-api/issues/138)


### Thursday, October 28, 2021

* Will
  - generating DSRA outputs
  - generating attribute data dictionary, will send to Tiegan for review
  - PSRA updates

* Drew
  - CSD aggregations are up on ES!
  - PSRA model factory changes underway

* Anthony
  - python optimizations
  - revisit repo compression
  - revisit checksum

* Damon
  - GitHub actions
  - Mandatory Training Courses
  - DSRA updates

* Joost
  - updated developer samples
  - TPAC/Inspire conference
  - pygeoapi updates
  - tomorrow working on Linked Data Pilot activities

### Tuesday, November 2, 2021

* Damon
  - DSRA CSD/SAUID maps
  - all data repos have their own pages now
  - data repo pages are updated
  - will work on release assets via GitHub Actions

* Anthony
  - some more time off this week
  - working with Arash on no-binary flag hack for pygeoapi

* Will
  - DSRA dictionary finished and sent to Tiegan for review, should be done by tomorrow
  - PSRA model run complete
  - FGP we are revisiting Social Fabric/Vulnerability
  - Main branch on opend-drr branch building

* Joost
  - review/merge PR's
  - continue working on linked data harvester
  - meet with Tiegan later this afternoon to discuss FGP publishing

* Drew
  - Met with Elastic support
  - Solution to mapping problems with point geometries implemented in 'update_psra_dsra_oct2021' branch


