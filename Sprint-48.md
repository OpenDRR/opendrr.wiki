### Due by December 16, 2021

Scrums: [Dec 7](#tuesday-december-7-2021) | [Nov 25](#thursday-november-25-2021) | [Nov 30](#tuesday-november-30-2021) 

## Sprint Goals:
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
* Final run of the national model (PSRA) (Tiegan) - in progress - just missing BC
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
* Website copy for RiskProfiler (Phil) - Joost to ask for update
* Shakemap Viz
  * Update maps to include shakemap layers (Damon) - NOT BLOCKING - BLOCKED BY PYGEOAPI See: https://github.com/OpenDRR/opendrr-api/issues/144
  * Discuss with Tiegan on map views required for FGP and then work with Carol to generate the MXD's (Joost, Will, Damon, Carol)
    * perhaps wait on H7???
* Finalize FGP metadata for DSRA (Joost, Tiegan)
* Security Documentation (Joost)
* DSRA Dashboards in Kibana (Drew)

## Demos:
* Shakemap (Damon)
* DSRA on FGP (Joost)
* Downloads site (Damon)
* GitHub Action for GPKG generation (Damon)
* Dashboard for DSRA (Drew)

***

## Scrum Notes:

### Tuesday, December 7, 2021

Drew
* Kibana Dashboards, setting up repo for saved objects

Anthony
* Looking into Go-Lang
* HR forms

Damon
* Geopackage automation 
* Shakemap visualizations

Joost
* Working FGP metadata, completed Leech River and Sidney scenario records
* Found bug with our pygeoapi for get capabilities
* HR related paper 
* OCG meetings this week

Will
* PSRA revisions going well
* tried to run build with QC data but there is an issue, perhaps with CSV headers

### Thursday, November 25, 2021

Damon:
- working on GitHub actions for generating GPKG’s
- data repo migration to downloads finished
- finishing updating links in nhsl and earthquake-scenarios pages

Will:
- reviewing physical exposure paper

### Tuesday, November 30, 2021

Damon:
- working on GitHub actions for generating GPKG’s
- updated nhsl readme generation
- nhsl and earthquake-scenarios pages links updated to align with data repo migration

Will:
- finished reviewing physical exposure paper
- worked on a GitHub page to help guide Jordan/H7 in the indexes/indicators
https://github.com/OpenDRR/riskprofiler/wiki/Layer-Guide
- continue revision of PSRA