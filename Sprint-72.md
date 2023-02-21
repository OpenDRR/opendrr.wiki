Tuesday, February 21, 2023 – Thursday, March 2, 2023

# Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - Drew (Sprint 72) 
    * Follow up on link-checker dead links - add issue to riskprofiler repo 

- [ ] French Language Translation - Drew/Anthony
    * in progress kickoff meeting is Feb 22 with H7 

- [ ] Wordpress Migration - Drew/Anthony - backlog
    * Will require new SA&A 3-6 month lead time
   
- [ ] Add additional DSRA scenarios Drew/Will/Anthony
    * opendrr-api/model-factory v1.4.4 (PR Pending) [ ] (Drew/Will)
    * request Damon walk us through the branch workflow 

- [ ] Document deployment process, see [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website#h7-riskprofiler) (80% complete) - Anthony - backlog (Sprint 72-74)
     * defer to french language deployment

- [ ] Tutorial with someone else running static site generation workflow - Anthony
     * defer to french language deployment - backlog (Sprint 72-74)

## GitHub

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Drew/Anthony
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README (Sprint 73)   - Drew/Anthony (40-50% done) 

- [ ] General update and review of all README LISEZMOI files and licenses
    - opendrr-api [ ], earthquake-scenarios [ ] (Drew) - sprint-72
    - python-env [ ] , riskprofiler [ ] (Anthony) - sprint-72

## Elasticsearch - Kibana - PostGIS

* Wiki Document Required data sets for version/subversion release (Drew) - Sprint 72
    * [ ] ES indices
    * [ ] pygeoapi config
    * [ ] vector tiles (Damon/Anthony)
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* [x] DFC Queries follow up (Drew/Will)

* [ ] add_data.sh - check and build from local sql dump if present - backlog sprint 73 - (Anthony)

* [ ] Run stack build in EC2 full scripted with AWS CLI - Sprint 73 (Drew, Anthony) 

## Data Dissemination

FGP: 
* [x] PSRA - in progress                                                    (Will - Waiting for CIO approval)
* [ ] DSRA each scenario - adding 4x new scenarios v1.4.3 - in progress     (Will)
* [x] NHSL
* [x] Exposure

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [ ] Rename Files in earthquake-scenarios to common names as per https://github.com/OpenDRR/earthquake-scenarios-2022-jrimando-google-drive/blob/main/ScenarioReview_TH_Oct2022.xlsx
    * [x] Rename Files in earthquake-scenarios 
    * [ ] Create change log to document rename
    * [ ] Updates to API/GeoPackages/VectorTiles etc. - sprint 72/73 (Drew Will)

New Datasets
need to add National EP-curves to our supported datasets 
* [ ] Add National EP-Curve Table to ES/PyGeoAPI - Drew
* [ ] Add to GitHub Pages download page - 
        - [ ] Review with Tiegan
* [ ] DFC (Joel Henderson) custom query: ldresAAL(low density residential) by FSAUID that would correspond to ldres_NumberofBldgs
    * RES-1 RES-2 RES-3A 
    * craft SQL query (Will) 
    * Attempt KQL query (Drew) 

## OpenDRR Administrative

* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will, Damon) - Sprint 72
    * https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios

* [ ] Follow up on NRCan blocking Github.io Downloads Page - Anthony
       - [ ] McAfee/Trellix

* [ ] Follow up AWS Account transfer from FGP to GSC:
    * Follow up with Glen Newton on:
        - [ ] 

## Demos:
Drew    - DFC Kibana Demo 
Anthony - DSRA Github Pages
Will    - ?? Surprise 


## Scrums:

### Tuesday, February 7, 2023
Drew - Procurement French, follow-up with Phil/Habitat-7 

Anthony - Investigate Stack build issue, too low on Disk Space
        - Investigating applying commit message to log to determine which 

Will - bug in add_data.sh DSRA_outputs2postgres failing on no arguments (line continuation error)

### Thursday, February 9, 2023
Will - latest Docker stack build
     - ran fine on DSRA branch, broke on master branch - somewhere around ruptures

Drew - chasing up broken 'Contact Us' email not accepting external messages
     - Riskprofiler French version contract amendment
     - Perparing Meeting with Kibana Users and Infrastructure Canada

### Tuesday, February 14, 2023

Anthony - Some progress on DSRA renaming
        - Some small tasks in linting
        - rupture xml parsing script bug

Will - re-built v1.4.4 on DSRA_processing branch and still found bug building on master branch
     - successful build on v1.4.4 with master branch
     - updates to README model-factory

Drew - link checker github, generation on LISEZMOI file in Github actions


Thursday February 16, 2023

Drew - Review Will's PR for model-factory and opendrr-api
     - Meetings with DFC and INF Canada

Anthony - Reviewing Will's PR
        - 

Will    - Editing up READMEs model-factory and opendrr-api

## Review:

Thursday February 16, 2023
