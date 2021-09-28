### Due by September 23rd, 2021

Scrums: [Sep 14](#tuesday-september-14-2021) | [Sep 16](#thursday-september-16-2021) | [Sep 21](#tuesday-september-21-2021) | [Sep 28](#tuesday-september-28-2021) 

## Sprint Goals:
* Finalize views & support edits/revisions (Will)
  * PSRA indicator revisions (Will) > Sprint 43
  * ~hex bin queries for all NHSL's and put in ES (Will, Drew)~
       * https://github.com/OpenDRR/opendrr-data-store/issues/49
  * QA/QC for DSRA indicators (Will w/ Tiegan) > Sprint 43
       * https://github.com/OpenDRR/opendrr-data-store/issues/54
  * Update FGP datasets > waiting on translations - Joost to follow up. > Sprint 43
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
* OpenDRR API pipeline tweaking (Anthony's backlog): > Sprint 43
    * Flexible CSV header loading and verification (Anthony, 50% complete?) [Issue model-factory#53](https://github.com/OpenDRR/model-factory/issues/53)
    * GitHub Actions for CI (Anthony)
    * Pipeline optimization (Anthony)
    * Migrate from Backblaze to S3 (Anthony, 50% complete?)
* ~Update add_data.sh - ES loading refactoring (Drew, Anthony, Damon) - We need a user story for this with tasks~
* Automatic milestones (Anthony) - some progress > Sprint 43
* ~Move content from data repo to nhsl repo (Damon, Joost)~
* View attributes in map preview on data repo (Damon, Joost) > NHSL done, working on DSRA > Sprint 43

## Demos:
* Pipeline optimization overview (Anthony) ⇒ Sprint 43
* ~Automated translation (Damon)~
* ~Map preview of attributes (Damon, Joost)~
* ~Quick showing [OpenDRR/pathways-paper](https://github.com/OpenDRR/pathways-paper) skeleton AsciiDoc template~
* ~Demo pygeoapi translations (Joost)~

***

## Scrum Notes:

### Tuesday, September 14, 2021
* Drew: 
    * Working on verifying updates to add_data.sh, new dsra repo, hexbins 
    * changes to indicator storage in ES, incorporate GSC space in index pattern generation
    * single index for national model
    * hexbin geometries added to ES
    * new prefix for indexes added to distinguish from system indices

* Damon
  * getting attributes into map previews, looking into descriptions for indicators

* Anthony
  * working on GitHub CLI milestone scripts
  * _(forgot to mention)_ learned of [Asciidoctor reveal.js converter](https://docs.asciidoctor.org/reveal.js-converter/latest/), impressed by its [showcase presentation](https://docs.asciidoctor.org/reveal.js-converter/latest/showcase/), learned some AsciiDoc tips from its [source](https://github.com/bentolor/java9to13/tree/master/docs) especially about sectioning

* Will
  * compiling updates for FGP, Phil needs to update text descriptions, we will need to have them translated
  * working on PSRA indicators

* Joost
  * debugging pygeoapi
  * going to start looking into moving the nhsl data into the nhsl repo

### Thursday, September 16, 2021
* Damon: 
    * Finishing up attributes for map previews, applying to all maps
    * Working on auto translation generic script
* Will
   * Working on QC DSRA
   * Reviewing a sample PSRA dataset subset, meeting with Phil later to go over new additional indicator
* Joost:
  * working with Damon on mapping
  * renewing ES keys
  * GitHub cleanup
* Anthony:
   * minor bug fix re: asset download links at OpenDRR/data ([#55](https://github.com/OpenDRR/data/issues/55))
   * while looking around for AsciiDoc `include` directive and sectioning best practices, came across [AsciiDoc Language Documentation
](https://github.com/asciidoctor/asciidoc-docs) and their use of a curious tool called [Antora](https://antora.org/) as the "multi-repository documentation site generator for tech writers who :heart: writing in AsciiDoc"

### Tuesday, September 21, 2021

* Anthony: 
  * GitHub Action fix for boundaries bug on the boundary repo
  * Work to finish up AsciiDoc template for Pathway’s paper

* Drew: 
  * Updating model factory 
  * Updating indices (eg. national PSRA)
  * Update indie names (remove all)
  * All but DSRA will be updated
  * opendrr prefix being added to index names

* Will: 
  * finishing up PSRA views
  * global hex bin geometries ready
  * continue updating PSRA layers - adding new indicator

* Damon: 
  * fixed GMPE bug
  * finished up with map attributes - waiting on feedback from Phil
  * Adding maps to DSRA pages

* Joost: 
  * meeting today with Phil from H7 to discuss Wordpress strategy
  * finished merging latest bug fixes from pygeoapi into opendrr/pygeoapi
  * will work on finishing up translations
  * once indices are updated, will generate a revised config for Arash


### Tuesday, September 28, 2021
* Will: 
  * DSRA - some more minor edits, added placeholder for new indicator 'MMI', added extra level of aggregation at CSD level
  * PSRA - finished creating new indicator Seismic Risk Index, still testing/reviewing pulling in new PSRA runs into the stack for eastern provinces
* Damon: 
  * Finished adding map attributes to all NHSL maps, waiting on feedback for final formatting
  * Working on DSRA maps


