Tuesday October 23, 2023 - Thursday November 2nd, 2023

# Sprint Goals:

## AWS Migration and Redeployment
- [ ] Obtain an AWS dev account for gsc-riskprofiler-dev - Anthony/Drew
- [ ] Run through Arash's deployments scripts - Anthony/Drew
    - in HC riskprofiler-dev account - Anthony/Drew
      - [x] VPC
      - [x] Route53
      - [ ] Cloudformation
      - [ ] Manual API configuration
    - in gsc-riskprofiler-dev - Anthony/Drew
      - [ ] VPC
      - [ ] Route53
      - [ ] Cloudformation
      - [ ] Manual API configuration
- [ ] Investigate whole environment cloning or reassignment
- [ ] Gate-0 Project Gating form (Drew)

- [x] Define a transfer strategy for:
    - [x] Application Code (on Github no transfer required)
    - [x] Cloud infrastructure code (gccode)
    - [x] Preserve: Architecture diagrams, Deployment process, VA Scans, Disaster Recovery (gc-docs)
    - [x] Data migration between s3 buckets on different environment - Drew/Anthony

## RiskProfiler
- [ ] Add additional DSRA scenarios Drew/Will/Anthony
    * 13 new Scenarios 
        - [x] Vector Tiles     
        - [x] GeoPackages      
        - [x] ES Indices - Drew/Anthony/Will
        - [ ] Pygeoapi records - Drew/Anthony/Will
        - [x] Add to release Assets  - Will, Anthony
        - [x] Scenario Descriptions in need of Translation - Will/Phil  
        - [ ] add to riskprofiler

## GitHub
- [ ] General update and review of all README LISEZMOI files and licenses
    - [ ] opendrr-api (Drew)
    - [ ] earthquake-scenarios (Drew)
    - [ ] python-env (Anthony)
    - [ ] riskprofiler (Anthony)
    - [ ] Review any missing LISEZMOI files and translate existing README using Deepl (Will) 

## Elasticsearch - Kibana - PostGIS
* Wiki Document Required data sets for version/subversion release - December (Drew)
    * [ ] ES indices
    * [ ] pygeoapi config
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

## Data Dissemination
FGP: 
* [x] PSRA - in progress                                                (Will - Waiting for CIO approval) - sent for review Phil/Tiegan
* [x] DSRA each scenario - adding 4x new scenarios v1.4.3 - in progress (Will)
* [x] DSRA each scenario - adding all 9 scenarios v1.4.4 - in progress  (Will)
* [x] DSRA each scenario - 13 new scenarios (Will) - ESRI links available, ready to be sent for review - Pending Phil L. review
* [x] NHSL
* [x] Exposure

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario - (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [ ] Updates to API Check during environment migration - (Drew/Anthony)


## OpenDRR Administrative
* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew)
    * https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios
* [x] Wiki cloud cost page - Will

## Demos:
* Anthony - VPC 
* Drew    - S3 bucket transfer
* Will    - CGM 


## Scrum Notes:
### Tuesday October 24, 2023

### Thursday October 26, 2023
Will - no updates
     - list of FGP records
     - * Add extra step in DSRA processing wiki page (Add to FGP)

Anthony - helping Meg get OQ running on her machine
        - Working on Cloudformation
        - A few rollback errors - due to existing buckets

Drew - Working with Anthony on CloudFormation
     - Cloud experimentation team meeting - pathway forward

### Tuesday October 31, 2023
Anthony - helping Meg run OpenQuake
        - Working through CloudFormation
        - Working with Phil on Flow-R

Will - Updated wiki pages
     - Earthquake-scenarios
     - Wiki for prod usage stats

Drew - Meeting with SSC
     - Assist Anthony with CloudFormation
     

# Deadwood Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - backlogged
    * Follow up on link-checker dead links - add issue to riskprofiler repo  - Anthony
    * [ ] Request Damon walk us through GitHub pages workflow - backlog - Anthony

- [ ] Fix bug with French Language Carousel 'En savoir plus' ([OpenDRR/riskprofiler#118](https://github.com/OpenDRR/riskprofiler/issues/118)) - backlogged - Anthony

- [ ] OpenDRR Traffic Stats ([OpenDRR/opendrr#140](https://github.com/OpenDRR/opendrr/issues/140)):
    - [ ] Stats for Riskprofiler (AWS) - Anthony/Drew
    - [ ] Stats for Asset Downloads (GitHub) - Anthony

- [ ] Review GitHub LFS costs - Anthony 
- [ ] Add new pages for 13 new DSRA scenarios

## GitHub
- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Drew/Anthony - Backlog
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README   - Drew/Anthony (40-50% done)  - Backlog

## Elasticsearch - Kibana - PostGIS
* [ ] add_data.sh - check and build from local sql dump if present (Backlog) - (Anthony)
* [ ] Run stack build in EC2 full scripted with AWS CLI (Backlog) - (Drew, Anthony) 
        - [ ] test build in podman - (Backlog)

## Data Dissemination
OpenDRR Web Portal (GitHub Pages):
* [ ] Revamp <https://opendrr.github.io/en/> (<https://opendrr.github.io/fr/>) to make them official-looking (especially it is often referred to in GSC slide decks) - Anthony (backlog)
    * [ ] Upgrade to latest GCWeb for Jekyll - Anthony (backlog)
    * [ ] Add proper links and contents - Anthony (backlog)
