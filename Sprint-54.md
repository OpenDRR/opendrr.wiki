### Due by March 24, 2022 (Review on March 28)

Scrums: [Mar 15](#tuesday-march-15-2022) | [Mar 17](#thursday-march-17-2022) | [Mar 22](#tuesday-march-22-2022)

## Sprint Goals:
* Finalize views & support edits/revisions
  * PSRA indicator revisions - waiting on Tiegan to merge final edits, we have them in PostGIS, Drew will review and load in ES
    * GPKG generation via GitHub Actions for release assets (Damon)
    * ~CSV's to be added to release assets (Damon confirm process)~
    * ~Damon to create GitHub pages/workflows~
    * Additional aggregations for PSRA if needed (Will) - Draft aggregations are completed, need to review with Phil/Tiegan
* Publish FGP records (Joost)
  * [x] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure
    * [x] Social Fabric - Will sent on Feb 11
    * ~[ ] Multi-Hazard~
    * [ ] PSRA
    * [x] DSRA 1KM, 5KM, 25KM - Joost to get translations and Will to send with latest MXD's
  * [ ] Review revised FGP data layers (Murray, Phil, Tiegan, Joost, Will)
    * [x] Physical Exposure
    * [x] Social Fabric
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
* Security Documentation (Joost)
* DSRA Dashboards in Kibana (Drew) - 1/5 done > 55
* Use of XZ-compressed repos to reduce Git LFS data storage and bandwidth usage (Anthony)
* Unclipped Hexbin layers (Drew) - needs to be put into ES
* ~Dockerize Wordpress experimentation (Anthony)~
* Generate layer tiles (Joost) - Done with SAUID, all but one CSD done, will work on hex bin layers next.
* ~Discussion via web form implementation (Damon)~

## Demos:
* FGP records (Social Vulnerability, DSRA, etc.)(Joost)
* Canada SRM2 Repo (Damon)
* Wordpress container (Anthony)
* FGP geospatial services (Will)
* ~DSRA downloads maps (Damon)~

***

## Scrum Notes:

### Tuesday, March 15, 2022

Damon:

* Canada SRM 2 pages and actions almost ready

Anthony:
* supporting Tiegan and Jeremy on AWS/GitHub work
* today will work on dockerizing wordpress

Drew:
* working on getting new indices into ES
* PR review for SRM 2

Will:
* Reviewing FGP material
* starting into PSRA today
* Updated data dictionary with hex bins

### Thursday, March 17, 2022

Damon:
* PR for CanadaSRM2 in
* Working on getting vector tiles into GitHub pages

Anthony:
* loose ends in boundaries repo
* supporting Jeremy on AWS work
* dockerization of Wordpress

Drew:
* loading hex bin’s into ES
* will work on workflow on updating ES

Will:
* reviewing FGP services and documenting issues
* waiting on NHSL translation

### Tuesday, March 22, 2022

Anthony:

* working with Jeremy to get OQ running on his local machine
* set up and configured Tiegan server to not use root user
* working on Docker container for Wordpress

Damon:

* off yesterday
* got vector map tiles in the download maps
* working on getting alternate scenarios

Will:

* away on Friday
* sent off revision of NHSL and DSRA to FGP
* exports for DSRA and PSRA is complete (sent links)
* Hazus
* PSRA hexbins

