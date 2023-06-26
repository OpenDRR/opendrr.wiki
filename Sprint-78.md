Monday, June 12, 2023 – Monday, June 26, 2023

# Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - Sprint 79 
    * Follow up on link-checker dead links - add issue to riskprofiler repo  - Anthony

- [ ] Add additional DSRA scenarios Drew/Will/Anthony
    * [x] opendrr-api/model-factory v1.4.4 (PR Pending)  (Drew/Will)
    * [ ] request Damon walk us through the branch workflow - no longer required
    * 13 new Scenarios - [x] Vector Tiles     
                       - [x] GeoPackages      
                       - [ ] ES Indices       
                       - [ ] Pygeoapi records 
                       - [ ] Add to release Assets  
                       - [ ] Scenario Descriptions in need of Translation  
    * [ ] Request Damon walk us through GitHub pages workflow - Sprint 79

- [x] Tutorial with someone else running static site generation workflow: Tuesday June 27, 2023 - Anthony

- [x] Document deployment process, see [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website#h7-riskprofiler) (85% complete) - Anthony


## GitHub

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing (Backlog) - Drew/Anthony 
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README (Backlog)   - Drew/Anthony (40-50% done) 

- [ ] General update and review of all README LISEZMOI files and licenses - Sprint 79
    - [ ] opendrr-api (Drew)
    - [ ] earthquake-scenarios (Drew)
    - [ ] seismic-risk-model (Anthony) - README/LISEZMOI done (PR pending); to figure out where to add French licence.
    - [ ] python-env (Anthony)
    - [ ] riskprofiler (Anthony)

## Elasticsearch - Kibana - PostGIS

* Wiki Document Required data sets for version/subversion release (Drew)
    * [ ] ES indices - Sprint 79
    * [ ] pygeoapi config - Sprint 79
    * [x] vector tiles (Damon/Anthony)
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* [ ] add_data.sh - check and build from local sql dump if present (Backlog) - (Anthony)

* [ ] Run stack build in EC2 full scripted with AWS CLI (Backlog) (Drew, Anthony) 
        - test build in podman


## Data Dissemination

FGP: 
* [x] PSRA - in progress                                                (Will - Waiting for CIO approval) - sent for review Phil/Tiegan
* [x] DSRA each scenario - adding 4x new scenarios v1.4.3 - in progress (Will)
* [x] DSRA each scenario - adding all 9 scenarios v1.4.4 - in progress  (Will)
* [ ] DSRA each scenario - 13 new scenarios (Will) - ESRI links available, ready to be sent for review
* [x] NHSL
* [x] Exposure

OpenDRR Web Portal (GitHub Pages):
* [ ] Revamp <https://opendrr.github.io/en/> (<https://opendrr.github.io/fr/>) to make them official-looking (especially it is often referred to in GSC slide decks) - Anthony (backlog)
    * [ ] Upgrade to latest GCWeb for Jekyll - Anthony (backlog)
    * [ ] Add proper links and contents - Anthony (backlog)

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [ ] Updates to API/ (Drew/Anthony)

New Datasets
need to add National EP-curves to our supported datasets 
* [ ] Add National EP-Curve Table to ES/PyGeoAPI - Drew 
* [ ] Add to GitHub Pages download page (backlog) - Will
        - [ ] Review with Tiegan

## OpenDRR Administrative

* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will)
    * https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios

* [ ] Follow up AWS Account transfer from FGP to GSC:
    - [ ] Gate-0 Project Gating form (Drew) potentially no longer relevant
    * Follow up with Glen Newton on: - ON HOLD
        - [ ] Fresh SA&A and ATO - ON HOLD
        - [ ] Document with screenshots all of the required security controls - ON HOLD
        - [ ] Define a transfer strategy for: - ON HOLD
                 - Application Code (on Github no transfer required) - ON HOLD
                 - Cloud infrastructure code (gccode)  - ON HOLD
                 - Preserve: Architecture diagrams, Deployment process, VA Scans, Disaster Recovery - ON HOLD

- [ ] Study the technical aspects of AWS Account transfer and practise
    - [ ] Ask Arash to give us a Quick-Start Tutorial session
    - [ ] Try our hands on AWS CloudFormation etc. with LocalStack
    - [ ] Explore migrating from CloudFormation CDK

## Demos:
* Anthony - ???
* Drew    - ???
* Will    - ???


## Scrums:

### Thursday, June 1, 2023
## Anthony
- Made minor fixes (e.g. French punctuations) for https://opendrr.github.io/seismic-risk-model GitHub Pages
- Studying latest version on GCWeb and gcweb-jekyll; to update all our GitHub Pages with latest GCWeb starting with our https://opendrr.github.io/ portal page
- Will contact Arash for quick tutorial session on AWS Account migration

## Will
- Continue work on FGP pages (13 scenarios).
- Create issue for PR for earthquake-scenarios to get newest geopackages into assets for use in FGP records.

## Drew
- Ran stack build on AWS, if all goes well, will dump the indexes.
- Work on documentation.


### Tuesday, June 6, 2023

### Thursday, June 8, 2023
Drew - Back from leave

Will - 13 Scenarios ready in FGP, publish request

Anthony - Discussing plans to migrate RiskProfiler from FGP AWS to StatsCan Azure


### Thursday, June 15, 2023
Anthony - Slowly working on earthquake scenarios
        - wrote python script to take Will's extents to append entries to RiskProfiler Data page
        - Seismic Risk Model PR merged - renaming issues "beta" 

Drew - 13 Scenario ES indices dumping to json
     - Approving Will's PR 

Will - Working on documentation for Process for Adding New DSRA Scenarios



### Tuesday, June 20, 2023
missing
### Thursday, June 22, 2023
Anthony - FSDH, meeting with other research scientists (PGC) on high performance clusters etc, follow up on DPS (for AWS), starting review on github pages for additional 13 scenarios, AWS training

Will - working in sql workflow (have not started), starting liquifaction project with Phil L, SDM, 9 scenarios and seismic risk approved and released on open.canada.ca, check for french translation for 13 scenarios

## Review:

Monday, June 26, 2023