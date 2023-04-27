Tuesday, April 19, 2023 – Monday, May 1, 2023

# Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo
    * Follow up on link-checker dead links - add issue to riskprofiler repo  - Anthony

- [ ] French Language Translation - Drew/Anthony
    * in progress
    * French tutorial session on March 14, 2023
    * all tech staff to obtain WP backend accounts
    * Prepare

- [ ] Add additional DSRA scenarios Drew/Will/Anthony
    * opendrr-api/model-factory v1.4.4 (PR Pending) [ ] (Drew/Will)
    * request Damon walk us through the branch workflow 
    * 13 new Scenarios - Vector Tiles
                       - GeoPackages
                       - ES Indices
                       - Pygeoapi records
                       - Add to release Assets


- [ ] Tutorial with someone else running static site generation workflow - Anthony
     * defer to french language deployment

- [ ] Document deployment process, see [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website#h7-riskprofiler) (80% complete) - Anthony
     * defer to french language deployment

## GitHub

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Drew/Anthony 
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README (Sprint 77)   - Drew/Anthony (40-50% done) 

- [ ] General update and review of all README LISEZMOI files and licenses
    - opendrr-api [ ], earthquake-scenarios [ ] (Drew)
    - python-env [ ] , riskprofiler [ ] (Anthony)

## Elasticsearch - Kibana - PostGIS

* Wiki Document Required data sets for version/subversion release (Drew)
    * [ ] ES indices
    * [ ] pygeoapi config
    * [ ] vector tiles (Damon/Anthony)
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* [ ] add_data.sh - check and build from local sql dump if present (Backlog - sprint 77) - (Anthony)

* [ ] Run stack build in EC2 full scripted with AWS CLI (Backlog - sprint 77) (Drew, Anthony) 
        - test build in podman


## Data Dissemination

FGP: 
* [ ] PSRA - in progress                                                (Will - Waiting for CIO approval)
* [x] DSRA each scenario - adding 4x new scenarios v1.4.3 - in progress (Will)
* [x] DSRA each scenario - adding all 9 scenarios v1.4.4 - in progress  (Will)
* [ ] DSRA each scenario - 13 new scenarios (Will)
* [x] NHSL
* [x] Exposure

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [x] Create change log to document rename [OpenDRR/earthquake-scenarios#78](https://github.com/OpenDRR/earthquake-scenarios/issues/78) - Anthony
    * [ ] Updates to API/GeoPackages/VectorTiles etc. (Drew Will)

New Datasets
need to add National EP-curves to our supported datasets 
* [ ] Add National EP-Curve Table to ES/PyGeoAPI - Drew 
* [ ] Add to GitHub Pages download page - Will
        - [ ] Review with Tiegan

## OpenDRR Administrative

* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will)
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
* Anthony - Github pages or AWS 
* Drew    - Gate-0 Project Gating Form
* Will    - ???


## Scrums:

Tuesday April 25, 2023
Drew - Cloud Intake Form
Anthony - Reached out to Phil E. yesterday - most bugs appear to be fixed "99.5% complete"
        - Following up on FSDH

Will - v1.4.4 DSRA vector tiles complete
     - updates to FGP records - hampered by telework

Thursday April 27, 2023
Anthony - DSRA scenario descriptions collated to wiki page
        - fsdh datahub meetings
        - French language feedback

Drew - Project Gating Form Gate-0

Will - Stuck out of VPN with 
     - Reviewing FGP records for DSRA records, Phil to Review

Review:
May 1, 2023