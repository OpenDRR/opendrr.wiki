### Due by January 13, 2022

Scrums: [Dec 21](#tuesday-december-21-2021) | [Dec 23](#thursday-december-23-2021) | [Dec 30](#tuesday-december-30-2021) | [Jan 4](#tuesday-january-4-2022) | [Jan 6](#thursday-january-6-2022) | [Jan 11](#tuesday-january-11-2022)

## Sprint Goals:
* Finalize views & support edits/revisions (Will)
  * PSRA indicator revisions - 95% done, waiting on input from Tiegan (Will)
    * Damon to start on the GPKG generation via GitHub Actions
  * ~Update FGP datasets, waiting on: NO LONGER WAITING ON THIS, WILL SEND PHYSICAL EXPOSURE~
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
  * [x] Disclaimer (Phil)
  * [x] Prep legend files (MXD's) for FGP data [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Fabric
    * [ ] Multi-Hazard
    * [ ] PSRA
    * [ ] DSRA
* Final run of the national model (PSRA) (Tiegan) - in progress - just missing parts of BC, document out for review.
  * Will to review documentation (Open file)
* OpenDRR API pipeline tweaking
    * GitHub Actions for CI (Anthony)
    * Pipeline optimization (Anthony)
    * ~Migrate from Backblaze to S3 (Anthony, 50% complete?) - moving to release assets~
* ~Automatic milestones (Anthony)~
* ~Draft of CanSRM1 technical document (Tiegan)~
* Pathways Paper:
  * Architecture (Drew, Will)
  * Requirements (Joost)
  * Lessons learned (Anthony)
  * Future developments (Anthony)
* Website copy for RiskProfiler (Phil) - Joost to ask for update
* Shakemap Viz
  * Update maps to include shakemap layers (Damon) - NOT BLOCKING - BLOCKED BY PYGEOAPI [See issue](https://github.com/OpenDRR/opendrr-api/issues/144)
  * Discuss with Tiegan on map views required for FGP and then work with Carol to generate the MXD's (Joost, Will, Damon, Carol) [See issue](https://github.com/OpenDRR/downloads/issues/14)
    * perhaps wait on H7???
* ~Finalize FGP metadata for DSRA (Joost, Tiegan)~
* Security Documentation (Joost)
* DSRA Dashboards in Kibana (Drew)
* pygeoapi configuration automation (Joost, Anthony)
* info-viz updates (Damon)

* Will update layer guide for h7
* descript for charts (Tiegan)

## Demos:
* ~Shakemap viz (Damon)~
* ~DSRA on FGP (Joost)~
* ~Dashboard for DSRA (Drew)~
* ~Github Actions with pull requests (Damon)~
* ~Open file figures (Tiegan)~

***

## Scrum Notes:

### Tuesday, December 21, 2021

Damon:

* Github actions for GPKG's now working - issuing pull request
* learning React for the info-viz

Drew:

* blocked on Kibana work due to Log4J vulnerability
* deploying dependabot on repos

Will:

* python environment set up for Q/A
* Phil had some edits on the risk profile and they have been implemented

Joost:

* working on Pathways paper
* OGC and W3C work
* cleaning up repo's

### Thursday, December 23, 2021

Anthony:

* dependabot vs. debian packages work with Drew, determining what the best approach is
* coding test yesterday

Damon:

* working on React components in info-viz repo
* working on GPKG export GitHub Action

Will:

* PSRA revisions and bug fixes
* Working on Social Fabric revisions
* PSRA indicator spreadsheet

Joost:

* Pathways paper edits and editions
  * PR in waiting for Anthony's review
  * will add more architecture diagrams
* Repo cleanup this week

### Thursday, December 30, 2021

Anthony:

* looking into checksum for verifying release assets

Damon:

* working on React components in the info-viz repository
* GPKG GitHub actions for initiating PR requiring an access token so looking into a workaround

Joost

* working on phase two security controls
* updating Pathways paper

### Tuesday, January 4, 2022

Anthony:

* Working on updating packages for Debian

Drew:

* Dependabot administration
* Blocked by staging environment outage

Joost:

* Completed review of Phase 2 SCTM. Need to meet with security and document controls.
* Will start GitHub clean-up
* Will configure Dependabot on remaining repositories

Damon:

* React component development. Developer samples in info-viz are no longer working
* Github Action Security best practices being reviewed and implemented where needed

Will:

* PSRA checks, waiting on Phils review of the Earthquake Risk profile
* Social Fabric updates for the next days

### Thursday, January 6, 2022

Damon:

* Dependabot updates
* Still working on the React components

Drew:

* Integrating new PSRA models
    * All but BC in
* Event-based risk datasets will be added to the PSRA collection
    * Every province and territory
* Working on Dashboards 

Anthony:

* Mandatory courses
* Working on Elasticsearch module for Debian
* Working on static website of RiskProfiler

Joost:

* GitHub cleanup continues
* Facilitating H7 access to staging
* Planning on continuing writing Pathways paper

### Tuesday, January 11, 2022

Damon:
* Making progress on info-viz
* Shake-map visualization
  * CSD rendering improvement

Will:
* PSRA changes in build with Drew (Master)
* Some more tweaking on the earthquake risk matrix, working with Phil
* There is a PSRA indicator change, changed in scripts already
* Working on Social Fabric
  * Addressing comments/concerns from Jackie
  * This is a dependency for earthquake risk indicators
* Pathways paper

Drew:
* PSRA results integration
* Landslide work
* IP is whitelisted so can work on Dashboards

Joost:

* GitHub cleanup continues
* Planning on continuing writing Pathways paper
* Off on Thursday-Friday
