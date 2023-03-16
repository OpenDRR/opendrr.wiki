Tuesday, March 6, 2023 – Thursday, March 16, 2023

# Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - Drew (Sprint 72) 
    * Follow up on link-checker dead links - add issue to riskprofiler repo 

- [ ] French Language Translation - Drew/Anthony
    * in progress kickoff meeting is Feb 22 with H7 

- [ ] Add additional DSRA scenarios Drew/Will/Anthony
    * opendrr-api/model-factory v1.4.4 (PR Pending) [ ] (Drew/Will)
    * request Damon walk us through the branch workflow 

- [ ] Document deployment process, see [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website#h7-riskprofiler) (80% complete) - Anthony - backlog (Sprint 74)
     * defer to french language deployment

- [ ] Tutorial with someone else running static site generation workflow - Anthony
     * defer to french language deployment - backlog (Sprint 74)

## GitHub

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Drew/Anthony
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README (Sprint 73)   - Drew/Anthony (40-50% done) 

- [ ] General update and review of all README LISEZMOI files and licenses
    - opendrr-api [ ], earthquake-scenarios [ ] (Drew) - sprint-73
    - python-env [ ] , riskprofiler [ ] (Anthony) - sprint-73

## Elasticsearch - Kibana - PostGIS

* Wiki Document Required data sets for version/subversion release (Drew) - Sprint 73
    * [ ] ES indices
    * [ ] pygeoapi config
    * [ ] vector tiles (Damon/Anthony)
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* [ ] add_data.sh - check and build from local sql dump if present - backlog sprint 73 - (Anthony)

* [ ] Run stack build in EC2 full scripted with AWS CLI - Sprint 73 (Drew, Anthony) 

## Data Dissemination

FGP: 
* [x] PSRA - in progress                                                    (Will - Waiting for CIO approval)
* [x] DSRA each scenario - adding 4x new scenarios v1.4.3 - in progress (Will)
* [x] DSRA each scenario - adding all 9 scenarios v1.4.4 - in progress (Will)
* [x] NHSL
* [x] Exposure

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [ ] Rename Files in earthquake-scenarios to common names as per https://github.com/OpenDRR/earthquake-scenarios-2022-jrimando-google-drive/blob/main/ScenarioReview_TH_Oct2022.xlsx
    * [ ] Create change log to document rename [OpenDRR/earthquake-scenarios#78](https://github.com/OpenDRR/earthquake-scenarios/issues/78) - Anthony
    * [ ] Updates to API/GeoPackages/VectorTiles etc. - sprint 73 (Drew Will)

New Datasets
need to add National EP-curves to our supported datasets 
* [ ] Add National EP-Curve Table to ES/PyGeoAPI - Drew
* [ ] Add to GitHub Pages download page - 
        - [ ] Review with Tiegan

## OpenDRR Administrative

* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will, Damon) - Sprint 72
    * https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios

* [x] Follow up on NRCan blocking opendrr.github.io Downloads Page - Anthony
       - [x] McAfee/Trellix, see [OpenDRR/opendrr#122](https://github.com/OpenDRR/opendrr/issues/122#issuecomment-1454227130)

* [ ] Follow up AWS Account transfer from FGP to GSC:
    * Follow up with Glen Newton on:
        - [ ] Fresh SA&A and ATO
        - [ ] Document with screenshots all of the required security controls
        - [ ] Define a transfer strategy for:
                 - Application Code (on Github no transfer required)
                 - Cloud infrastructure code (gccode) 
                 - Preserve: Architecture diagrams, Deployment process, VA Scans, Disaster Recovery

## Demos:
* Anthony - DSRA New Scenarios
* Drew    - ????
* Will    - VS30 progress


## Scrums:

## Tuesday March 7, 2023
Anthony - Fixing add_data.sh stack build bugs
        - Got advice from Damon re:DSRA pages

Will - fixing add_data.sh stack build bugs
     - New Scenario geopackages
     - Starting on vector tile generation in EC2

Drew - Following up with RP French, back end stuff done, Content to be added next week

### Thursday, March 9, 2023
Will - Meeting with Phil and industrial re: exposure models

Drew - In the field next week 
     - Awaiting french language content and new RP deployment
     - Next RP static site generation and site deployment should be guided by Anthony but actually run by someone else

Anthony - 


### Tuesday, March 14, 2023

## Review:

Thursday March 16, 2023
