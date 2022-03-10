### Due by March 10, 2022

Scrums: [Mar 1](#tuesday-march-1-2022) | [Mar 3](#thursday-march-3-2022) | [Mar 8](#tuesday-march-8-2022)

## Sprint Goals:
* Finalize views & support edits/revisions
  * PSRA indicator revisions - Will to test this sprint > review and loading into Sprint 54
    * Damon to start on the GPKG generation via GitHub Actions
    * Damon to create GitHub pages/workflows > Sprint 54
    * Additional aggregations for PSRA (Will) > Sprint ???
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
* Security Documentation (Joost) > 54
* DSRA Dashboards in Kibana (Drew) - 1/5 done > 54
* Use of XZ-compressed repos to reduce Git LFS data storage and bandwidth usage (Anthony) > 54
* Unclipped Hexbin layers (Drew) - needs to be put into ES > 54
* Dockerize Wordpress experimentation (Anthony) > 54
* ~Shakemap visualizations in GitHub pages (Damon)~
* Generate layer tiles (Joost) > 54
* ~Document workflows (Damon, Anthony)~
* Discussion via web form implementation (Damon)

## Demos:
* FGP records (Social Vulnerability, DSRA, etc.)(Joost) > 54
* ~Shakemap visualizations (Damon)~
* ~Discussion post form (Damon)~
* ~Repo workflow for readme etc. (Damon)~
* ~Lintly options/alternatives (Anthony)~
* `Shakemap hex bins in Kibana (Drew)~

***

## Scrum Notes:

### Tuesday, March 1, 2022

### Thursday, March 3, 2022

### Tuesday, March 8, 2022

Anthony:

- OpenDRR/boundaries: Replaced gpkg-to-pgdump.yml with upload-opendrr-boundaries-sql.yml:
    - Use opendrr-boundaries.sql in the repo instead of the recreating opendrr-boundaries.dump from GeoPackages (for time-saving)
    - opendrr-boundaries.sql is split into 2GB-chunks before uploading as release assets
    - Fixes ([#34](https://github.com/OpenDRR/boundaries/issues/34); see [#36](https://github.com/OpenDRR/boundaries/issues/36).
- OpenDRR/python-env:
- (TODO) OpenDRR/opendrr-api: add_data.sh to...

Drew:

- writing a paper for Dave's landslide projects
- getting volcano project going
- working through Kibana
- helping Phil (H7) with some of the visualizations

Damon:

- did documentation for the release of the workflow and GitHub automation in the NHSL repo
- ...
- TODO (Anthony)

Will:

- TODO (Anthony)