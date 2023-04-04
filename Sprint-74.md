Tuesday, March 20, 2023 – Thursday, March 30, 2023

# Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - Drew (Sprint-75)
    * Follow up on link-checker dead links - add issue to riskprofiler repo 

- [ ] French Language Translation - Drew/Anthony/Makaila (Sprint-75)
    * in progress
    * French tutorial session on March 14, 2023
    * all tech staff to obtain WP backend accounts

- [ ] Add additional DSRA scenarios Drew/Will/Anthony
    * opendrr-api/model-factory v1.4.4 (PR Pending) [ ] (Drew/Will)
    * request Damon walk us through the branch workflow 

- [ ] Tutorial with someone else running static site generation workflow - Anthony
     * defer to french language deployment - backlog (Sprint 76)

- [ ] Document deployment process, see [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website#h7-riskprofiler) (80% complete) - Anthony - backlog (Sprint 76)
     * defer to french language deployment

## GitHub

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Drew/Anthony (Sprint 75)
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README (Sprint 75)   - Drew/Anthony (40-50% done) 

- [ ] General update and review of all README LISEZMOI files and licenses
    - opendrr-api [ ], earthquake-scenarios [ ] (Drew)
    - python-env [ ] , riskprofiler [ ] (Anthony)

- [ ] earthquake-scenarios PR-77 - Scenario Renaming

## Elasticsearch - Kibana - PostGIS

* Wiki Document Required data sets for version/subversion release (Drew) - Sprint 75
    * [ ] ES indices
    * [ ] pygeoapi config
    * [ ] vector tiles (Damon/Anthony)
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* [ ] Archive riskprofiler-cms repo (Anthony)

* [x] add_data.sh - check and build from local sql dump if present - (Anthony)

* [ ] Run stack build in EC2 full scripted with AWS CLI - Sprint 75 (Drew, Anthony) 


## Data Dissemination

FGP: 
* [ ] PSRA - in progress                                                    (Will - Waiting for CIO approval)
* [x] DSRA each scenario - adding 4x new scenarios v1.4.3 - in progress (Will)
* [x] DSRA each scenario - adding all 9 scenarios v1.4.4 - in progress (Will)
* [x] NHSL
* [x] Exposure

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [x] Rename Files in earthquake-scenarios to common names as per https://github.com/OpenDRR/earthquake-scenarios-2022-jrimando-google-drive/blob/main/ScenarioReview_TH_Oct2022.xlsx
    * [ ] Create change log to document rename [OpenDRR/earthquake-scenarios#78](https://github.com/OpenDRR/earthquake-scenarios/issues/78) - Anthony
    * [ ] Updates to API/GeoPackages/VectorTiles etc. - sprint 75 (Drew Will)

New Datasets
need to add National EP-curves to our supported datasets 
* [ ] Add National EP-Curve Table to ES/PyGeoAPI - Drew (Sprint 75)
* [ ] Add to GitHub Pages download page - Will (Sprint 75)
        - [ ] Review with Tiegan

## OpenDRR Administrative

* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will, Damon) - Sprint 75
    * https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios


* [ ] Follow up AWS Account transfer from FGP to GSC:
    - [ ] Gate-0 Project Gating form (Drew) (Sprint 75)
    * Follow up with Glen Newton on:
        - [ ] Fresh SA&A and ATO
        - [ ] Document with screenshots all of the required security controls
        - [ ] Define a transfer strategy for:
                 - Application Code (on Github no transfer required)
                 - Cloud infrastructure code (gccode) 
                 - Preserve: Architecture diagrams, Deployment process, VA Scans, Disaster Recovery

## Demos:
* Anthony - DSRA Adding new scenarios
* Drew    - Project Gating Form 
* Will    - ????


## Scrums:

### Tuesday March 21, 2023
Will    - Reviewing new links from Steve from FGP
        - Integrating PSRA revisions - PR
Anthony - Replace re-named geopackages
        - looking at adding new scenarios (13 to run) 
        -  
Drew    - Started playing AWS ec2 for add_data.sh


### Thursday, March 23, 2023
Will - 5 updated DSRA scenarios into FGP
     - Joost returned signed FGP paperwork
     - Working on surficial data model

Anthony - Slow progress on adding DSRA scenarios
        - Reached out to Mathieu / admin with DPS Record

Drew - French language translation buttons required
     - AWS EC2 stack build
     - 

### Tuesday March 28, 2023

Anthony - getting AWS credentials back
        - Started DSRA documentation
        - Some blockers with ES import 
        - RP French translation 

Will - Updating FGP records - more complicated than anticipated

Drew - Investigating use of podman 
     - Opendrr stack build on AWS

## Review:

Thursday March 30, 2023
