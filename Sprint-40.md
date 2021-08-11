### Due by August 26th, 2021

## Sprint Goals:
* Finalize views & support edits/revisions (Will)
  * hex bin queries for all NHSL's and put in ES (Will, Drew)
       * https://github.com/OpenDRR/opendrr-data-store/issues/49
  * update/revise physical exposure
       * https://github.com/OpenDRR/opendrr-data-store/issues/53
       * https://github.com/OpenDRR/openquake-inputs/issues/15
  * investigate upcoming psra changes (canada-srm2 repo)
       * https://github.com/OpenDRR/opendrr-data-store/issues/52
* Publish FGP records (Joost)
  * [x] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure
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
  * [ ] Disclaimer (Phil) [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Prep legend files (MXD's) for FGP data (Phil) [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
* Final run of the national model (PSRA) (Tiegan)
* Merge CQL feature branch into pygeoapi (Joost) - Tom K. said to wait for the bilingual patch [See issue pygeoapi#7](https://github.com/OpenDRR/pygeoapi/issues/7)
* Kibana sample visualizations (Drew) - seeking input from others, 5 done
* Draft Exposure OpenFile, discussion and validation sections (Phil)
* Project coordination mapping (Phil, Joost) - with Phil, to meet (set up) with Malaika and Nicky
* OpenDRR API pipeline tweaking (Anthony's backlog):
    * Flexible CSV header loading and verification (Anthony, 50% complete?)  [Issue model-factory#53](https://github.com/OpenDRR/model-factory/issues/53)
    * GitHub Actions for CI (Anthony)
    * Pipeline optimization (Anthony)
    * Migrate from Backblaze to S3 (Anthony, 50% complete?)
* Revised SCM to Stephen and Arash - gather feedback (Joost)
* Update add_data.sh - ES loading refactoring (Drew, Anthony, Damon)
* GeoJSON maps for the earthquakes repo (Damon)
* Jekyll sample app for GitHub pages (Damon, Joost)

## Demos:
* GitHub pages demo (Damon)
* Demo map previews on data site (Joost)
* Pipeline optimization overview (Anthony)
* Kibana demo (Drew)

## Scrum Notes:

### August 5

* Joost
  * working on pygeoapi enhancements
    * bilingual
    * records API (aka metadata)
    * CQL support

* Will
  * Finished 6/7 tasks from [OpenDRR/opendrr-data-store#53](https://github.com/OpenDRR/opendrr-data-store/issues/53).  Updated in current dev branch in model-factory as well.  Started a PR for revised source file in openquake-inputs waiting for Phil's approval.
  * Will continue on my other sprint goals (global fabric hexbin aggregation / investigate canada-srm2 repo).  Also helping with a internal review on Tiegan's new paper (developing a retrofit scheme for canada's national seismic risk profile)

* Anthony
  * exploring GitHub CLI for migrating issues to new milestones

* Damon
  * working on embedding GeoJSON map into markdown - BLOCK - https://github.com/DamonU2/earthquake-scenarios/tree/geojson-maps/scripts
  * working on legend

### Tuesday, August 10

Note: Anthony has trouble reconstructing the notes, but will be trying to improve the notes again soon.

* Will
  * Thursday: Git update on Slack (?)
  * Friday: Reviewing Tiegan's paper on retrofit scheme;..
  * reviewing some of the updates for physical exposure... Phil has a crude(?) PR... may need my help to write some queries. (Phil to meet with Murray today for...
  * Plan to start investigate canada-srm2 repo today or tomorrow...

* Damon
  * Maps ... all working, looking good... Jekyll page
  * bring information from earthquake-scenarios onto GitHub Pages, and try to make that automatically update every time
  * Tiegan has new a scenario in the folder... improve...

* Anthony
  * Updated and sent résumé (finally)
  * Started writing a test bash script which uses `gh` (GitHub CLI) to move issues to a new milestone, see [OpenDRR/opendrr-platform#126](https://github.com/OpenDRR/opendrr-platform/issues/126)