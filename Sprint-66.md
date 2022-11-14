# Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - Drew/Damon
       * Follow up on link-checker dead links - add issue to riskprofiler repo 

- [ ] French Language Translation - Drew/Anthony
       * Follow up with Julie

- [x] Rectify DSRA naming conventions - Anthony/Damon
       * Schedule Meeting with Tiegan

- [ ] Add additional DSRA scenarios Drew/Will/Anthony
       * wait for opendrr-api/model-factory v1.4.4 
***


- [ ] Document deployment process, see [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website#h7-riskprofiler) (80% complete) - Anthony

- [ ] Tutorial with someone else running static site generation workflow - Anthony

- [ ] Replace RiskProfiler SVG image in top left page - Anthony

## GitHub

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Damon/Drew
- [ ] Write GH action to run DEEPL and create LISEZMOI files on Changes to README    - Drew (40-50% done) 

## ElasticSearch - Kibana - PostGIS

- [x] v1.4.4 updates (Will)
    * [x] generate new geopackages when ready
    * [x] generate new required vector tiles

* Document Required data sets for version/subversion release (Drew) 
    * [ ] ES indices - Sprint 65
    * [ ] pygeoapi config  - Sprint 65
    * [ ] vector tiles (Damon/Anthony)  - Sprint 65
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* DSRA Dashboards in Kibana (Drew)
    * [ ] Open up comms with DFC again

## Data Dissemination\

- [ ] Limit Tile generation to zoom level (12) for 25km 
- [ ] Limit Tile generation to zoom level (14) for 1 km & 5km hexgrids - Will

* Generate layer tiles (Will, Anthony, Drew)
   v1.4.4 - [x] All for EPSG-3857 - GeoServer
          - [x] All for EPSG-4326 - GeoServer

## OpenDRR Administrative

* - [ ] Security Documentation (Drew) - Follow up with Joost

***

## Demos:
Drew    - DEEPL GH Action for READMEs
Anthony - Wordpress static demo


## Scrums:

Tuesday November 1, 2022

Damon   - No updates, working on README gh action
Will    - V1.4.4 stack branch, breaking on master branch
Drew    - No major updates, re-freshing knowledge github actions
Anthony - Finished Editing RiskProfiler SVG

Thursday November 3, 2022
Damon   - Some name change scripts
Anthony - Looking into add_data.sh bugs
Will    - Scenario tile generation
        - Bug with earthquake scenario branch
Drew    - familiarizing with gh actions

Tuesday November 8, 2022

Thursday November 10, 2022

## Review:

Monday November 14, 2022
