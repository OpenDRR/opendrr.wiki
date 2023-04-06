Tuesday, April 4, 2023 – Thursday, April 13, 2023

# Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - Drew
    * Follow up on link-checker dead links - add issue to riskprofiler repo 

- [ ] French Language Translation - Drew/Anthony/Makaila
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

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Drew/Anthony 
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README (Sprint 76)   - Drew/Anthony (40-50% done) 

- [ ] General update and review of all README LISEZMOI files and licenses
    - opendrr-api [ ], earthquake-scenarios [ ] (Drew)
    - python-env [ ] , riskprofiler [ ] (Anthony)

- [ ] earthquake-scenarios PR-77 - Scenario Renaming

## Elasticsearch - Kibana - PostGIS

* Wiki Document Required data sets for version/subversion release (Drew)
    * [ ] ES indices
    * [ ] pygeoapi config
    * [ ] vector tiles (Damon/Anthony)
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* [ ] add_data.sh - check and build from local sql dump if present - (Anthony)

* [ ] Run stack build in EC2 full scripted with AWS CLI (Drew, Anthony) 
        - test build in podman


## Data Dissemination

FGP: 
* [ ] PSRA - in progress                                                (Will - Waiting for CIO approval)
* [x] DSRA each scenario - adding 4x new scenarios v1.4.3 - in progress (Will)
* [x] DSRA each scenario - adding all 9 scenarios v1.4.4 - in progress  (Will)
* [x] NHSL
* [x] Exposure

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [ ] Create change log to document rename [OpenDRR/earthquake-scenarios#78](https://github.com/OpenDRR/earthquake-scenarios/issues/78) - Anthony
    * [ ] Updates to API/GeoPackages/VectorTiles etc. (Drew Will)

New Datasets
need to add National EP-curves to our supported datasets 
* [ ] Add National EP-Curve Table to ES/PyGeoAPI - Drew 
* [ ] Add to GitHub Pages download page - Will
        - [ ] Review with Tiegan

## OpenDRR Administrative

* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will, Damon)
    * https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios


* [ ] Follow up AWS Account transfer from FGP to GSC:
    - [ ] Gate-0 Project Gating form (Drew)
    * Follow up with Glen Newton on:
        - [ ] Fresh SA&A and ATO
        - [ ] Document with screenshots all of the required security controls
        - [ ] Define a transfer strategy for:
                 - Application Code (on Github no transfer required)
                 - Cloud infrastructure code (gccode) 
                 - Preserve: Architecture diagrams, Deployment process, VA Scans, Disaster Recovery

## Demos:
* Anthony - ????
* Drew    - Gate-0 Project Gating Form
* Will    - ????


## Scrums:

Thursday April 6, 2023
Anthony - experimenting with FSDH
        - setting up windows with aws sso and ssm
        - problem with stack build DSRA naming
        
Will - Testing 13 scenarios, bug found
     - next, generating geopackages and vector tiles

Drew - Project Gating for migrating Gate-0 cloud intake
     - Getting AWS working on windows


Tuesday April 11, 2023

## Review:

Thursday April 13, 2023