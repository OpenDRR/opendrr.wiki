### Due by February 10, 2022

Scrums: [Feb 1](#tuesday-february-1-2022) | [Feb 3](#thursday-february-3-2022) | [Feb 8](#tuesday-february-8-2022)

## Sprint Goals:
* Finalize views & support edits/revisions
  * PSRA indicator revisions - 95% done, waiting on input from Tiegan (Will) - still waiting on Lower Mainland
    * Damon to start on the GPKG generation via GitHub Actions
  * ~Social Fabric layer (Will)~
  * ~1KM hexbin geometry for DSRA (Will, Drew) - Will to generate, Drew to update ES~
  * ~5KM, 10KM, 25KM, 50KM, 100KM hexbin (Will, Drew) - Drew to update ES~
  * ~DSRA boundary layer (Will, Drew)~
  * ~Update pygeoapi configuration (Joost)~
* Publish FGP records (Joost)
  * [x] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure
    * [x] Social Fabric
    * ~[ ] Multi-Hazard~
    * [ ] PSRA
    * [ ] DSRA 1KM, 5KM, 25KM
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
    * [ ] DSRA (Carol)
* Final run of the national model (PSRA) (Tiegan) - in progress - just missing parts of BC, document out for review.
* OpenDRR API pipeline tweaking
    * Compression (Anthony)
    * GitHub Actions for CI (Anthony)
    * Pipeline optimization (Anthony)
* Pathways Paper:
  * Architecture (Drew, Will)
  * Requirements (Joost)
  * Lessons learned (Anthony)
  * Future developments (Anthony)
* ~Website copy for RiskProfiler (Phil)~
* ~Shakemap Viz~
  * ~Update maps to include shakemap layers (Damon) - NOT BLOCKING - BLOCKED BY PYGEOAPI [See issue](https://github.com/OpenDRR/opendrr-api/issues/144)~
  * ~Discuss with Tiegan on map views required for FGP and then work with Carol to generate the MXD's (Joost, Will, Damon, Carol) [See issue](https://github.com/OpenDRR/downloads/issues/14)~
* Security Documentation (Joost)
* DSRA Dashboards in Kibana (Drew) - 1/5 done
* pygeoapi configuration automation (Joost, Anthony) [See issue](https://github.com/OpenDRR/opendrr-api/issues/73)
* Get RiskProfiler code base into repo (Damon, Anthony, Joost)
* In stack build pull from versioned release assets (Drew, Anthony) > Sprint 52
* ~UML documentation for NHSL and earthquake-scenarios (Damon)~

## Demos:
* ~1KM hexbin layers (Will)~
* ~UML models (Damon)~
* ~Demo layers in pygeoapi on staging (Joost)~
* Kibana dashboard (Drew)
* Pathways paper (All)

***

## Scrum Notes:

### Tuesday, February 1, 2022

Damon:

* working on earthquake-scenarios release assets script - related to tags
* UML diagramming

Anthony:

* exploring best practices
* interviewing today
* will look at compression if time permits

Drew:

* moving revised and new indices to ES, requires some scripting, will push PR today
* pathways paper

Will:

* 1KM hex grid, almost ready to push to boundary repo
* writing queries for scenarios for 1KM grid
* pathways paper

Joost:

* pathways paper
* security documentation
* PyGeoAPI translation bug


### Thursday, February 3, 2022

Damon:

* finishing up UML
* working on Action for ensuring README files exist and have a French equivalent

Anthony:

* working on compression
* working on RiskProfiler static site bugs

Will:

* added hex bin geometries to boundaries repo
* working on stack changes to accommodate the hex bin layers


Drew:

* script to pull new shakemap, exposure indices to ES
* will do a PR today/tomorrow
* testing ES dump

Joost:

* looking at ways to generate and store vector tiles
* updating pygeoapi configuration


### Tuesday, February 8, 2022

Damon

* finished hexbin shakemaps into Github Pages
* will work on 1KM when available
* working on action to check for mandatory readme file

Anthony

* refactoring boundaries repo GitHub Actions
* fixing workflow issue where Actions are duplicated
* looking at ways to report on LFS usage
* compression

Drew

* pathways paper
* adding additional indices
* exploring ES dump to S3 bucket

Will

* PSRA is not fully running yet
* 1KM hexbin PR coming
* Some new indicators for DSRA so the data dictionaries need to be updated
* Social Fabric is good to go to FGP

Joost:

* fixing bug in pygeoapi generation script
* meetings