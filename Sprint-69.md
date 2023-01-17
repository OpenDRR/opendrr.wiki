Tuesday, January 10, 2023 – Thursday, January 19, 2023

# Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - Drew
    * Follow up on link-checker dead links - add issue to riskprofiler repo 

- [ ] French Language Translation - Drew/Anthony
    * In progress waiting on procurement

- [ ] Wordpress Migration - Drew/Anthony
    * Will require new SA&A 3-6 month lead time
   
- [ ] Add additional DSRA scenarios Drew/Will/Anthony
    * wait for opendrr-api/model-factory v1.4.4 - blocked by issue-236 (https://github.com/OpenDRR/opendrr-api/issues/236) - Drew 70%
    * request Damon walk us through the branch workflow 

- [ ] Document deployment process, see [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website#h7-riskprofiler) (80% complete) - Anthony
     * defer to french language deployment

- [ ] Tutorial with someone else running static site generation workflow - Anthony
     * defer to french language deployment

## GitHub

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Damon/Drew
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README    - Drew (40-50% done) 

- [ ] General update and review of all README files and licenses
    - model-factory, opendrr-data-store (Will)
    - opendrr-api, earthquake-scenarios (Drew)
    - python-env, riskprofiler (Anthony)

## Elasticsearch - Kibana - PostGIS

* Wiki Document Required data sets for version/subversion release (Drew) - Sprint 70 or 71
    * [ ] ES indices
    * [ ] pygeoapi config
    * [ ] vector tiles (Damon/Anthony)
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* DSRA Dashboards in Kibana (Drew)
    - [x] Open up comms with DFC again - Sprint 69 (January) 
    - [ ] Looking National EP curves - need to add National EP-curves to supported datasets

* Fix add_data.sh bug - single source for DSRA repo issue-236 (Drew, Anthony)
    - Mostly done - still working through 'master branch' bug 40-50% complete

* add_data.sh - check and build from local sql dump if present (Anthony)

* Run stack build in EC2 full scripted with AWS CLI - Sprint 69 (Drew, Anthony) 

## Data Dissemination

FGP: 
* [x] PSRA - in progress                                                    (Will - Waiting for CIO approval)
* [ ] DSRA each scenerio - adding 4x new scenarios v1.4.3 - in progress     (Will)
* [x] NHSL
* [x] Exposure

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario (Anthony, Will)

## OpenDRR Administrative

* - [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will, Damon) - Sprint 70 (January) 

***

## Demos:
Drew    - add_data.sh DSRA repo/branch bug

Anthony - DSRA GitHub pages - inner workings



## Scrums:

### Thursday, January 12, 2023
Will - Creating new tiles for the new 1.4.4 hexgrid (9 scenarios). Should be finished this task by today and upload the 7z to my onedrive.

Anthony - 

Drew - Success with procurement/contract security we can move forward with the H7/French contract - no need for Anthony to do the french all himself
     - Fixed bug in updated add_data.sh script - final testing with master/main branch

### Tuesday, January 17, 2022

Anthony - Looking into DSRA github pages

Will - New tiles completed 
     - Waiting for FGP 
     - starting on fixing repo documentation/Readme etc

Drew - Edits to model-factory ruptures import script


## Review:

Thursday January 19, 2023
