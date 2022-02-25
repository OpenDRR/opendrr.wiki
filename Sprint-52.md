### Due by February 10, 2022

Scrums: [Feb 15](#tuesday-february-15-2022) | [Feb 17](#thursday-february-17-2022) | [Feb 22](#tuesday-february-22-2022)

## Sprint Goals:
* Finalize views & support edits/revisions
  * PSRA indicator revisions - 95% done, waiting on input from Tiegan (Will) - under revision
    * Damon to start on the GPKG generation via GitHub Actions
* Publish FGP records (Joost)
  * [x] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure
    * [x] Social Fabric - Will sent on Feb 11
    * ~[ ] Multi-Hazard~
    * [ ] PSRA
    * [ ] DSRA 1KM, 5KM, 25KM - Joost to get translations and Will to send with latest MXD's
  * [ ] Review revised FGP data layers (Murray, Phil, Tiegan, Joost, Will)
    * [ ] Physical Exposure
    * [ ] Social Fabric
    * ~[ ] Multi-Hazard~
    * [ ] PSRA
    * [ ] DSRA
  * [x] Prep indicator tables for FGP documentation resources (Phil (NHSL), Tiegan (PSRA,DSRA), Joost)
  * [x] Fitness for purpose statement (Phil) DRAFT for Murray & Tiegan [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Disclaimer (Phil)
  * [x] Prep legend files (MXD's) for FGP data [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Fabric
    * ~[ ] Multi-Hazard~
    * [ ] PSRA
    * [x] DSRA (Carol)
* Final run of the national model (PSRA) (Tiegan) - in progress - under revision
<!--
* OpenDRR API pipeline tweaking
    * GitHub Actions for CI (Anthony)
    * Pipeline optimization (Anthony)
* NRCan AWS tech support and documentation (Anthony)
-->
* ~Pathways Paper (Joost)~
* Security Documentation (Joost)
* DSRA Dashboards in Kibana (Drew) - 1/5 done
* ~pygeoapi configuration automation (Joost, Anthony) [See issue](https://github.com/OpenDRR/opendrr-api/issues/73)~ BACKLOG 
* ~Get RiskProfiler code base into repo (Damon, Anthony, Joost)~
* ~In stack build pull from versioned release assets (Drew, Anthony)~ BACKLOG
* ~Elasticsearch dump/backup in S3 (Drew)~
* Use of XZ-compressed repos to reduce Git LFS data storage and bandwidth usage (Anthony) → Sprint 53
* Unclipped Hexbin layers (Will)
* Dockerize Wordpress experimentation (Anthony)

## Demos:
* ~Kibana dashboard (Drew)~
* ~Pathways paper (All)~
* FGP records (Social Vulnerability, DSRA, etc.)(Joost)
* ~1km non-clipped Hexbin (Will)~

***

## Scrum Notes:

### Tuesday, February 15, 2022

Anthony:

* Supporting Tiegan on AWS issues
* Working with Jeremy
* Trying to get compression

Drew:

* Merged PR with 1KM shake map hex bins, a few more coming
* ES dump is working but it takes 24hrs, in S3 now

Will:

* Reviewing Carol’s MXD’s, will meet with Tiegan to review
* Working on PSRA generation

### Thursday, February 17, 2022

Anthony:
* supporting Jeremy and Tiegan with AWS - disk space issues

Drew:
* reminder that sandbox is not for mission critical applications
* 1KM hex bins are loaded in staging
* working on pie-charts in Kibana

Will:

* RGB values for Hexbins sent to Phil
* met with Tiegan about the shake maps
* will prep translations

Joost:

* HR
* pygeoapi configuration edits

### Tuesday, February 22, 2022

Will:

* sent dsra hexbin layers/mxd to FGP
* sent updated dsra descriptions for french translation
* updated dsra to include 2 more indicators from exposure, 5 in total, merged into master opendrr/model-factory
* continue working on an unclipped version of hexbin geometries and associated tables

Joost:

* Pathways paper
* patched pygeoapi to fix translation issue
* testing pygeoapi patch, then prompt Arash to update

Drew:

* updating indices with new indicators
* updating Kibana
* away Thursday and Friday AM

Anthony:

* AWS support to science team
  * looking at backup of Tiegan's instances