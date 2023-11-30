Wednesday November 8th, 2023 - Thursday November 16th, 2023

# Sprint Goals:

## AWS Migration and Redeployment
- [ ] Obtain an AWS dev account for gsc-riskprofiler-dev - Anthony/Drew
- [ ] Run through Arash's deployments scripts - Anthony/Drew
    - in HC riskprofiler-dev account - Anthony/Drew
      - [x] VPC
      - [x] Route 53
      - [ ] CloudFormation
      - [ ] Manual API configuration
    - in gsc-riskprofiler-dev - Anthony/Drew
      - [ ] VPC
      - [ ] Route 53
      - [ ] CloudFormation
      - [ ] Manual API configuration
- [ ] Investigate whole environment cloning or reassignment
- [ ] Gate-0 Project Gating form (Drew)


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
- [ ] Wrong line color on Probabilistic FSA Exceedance Curve
      - [ ] Fix in static site files
      - [ ] Fix in WP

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
GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario - (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [ ] Updates to API Check during environment migration - (Drew/Anthony)

## OpenDRR Administrative
* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will)
        * https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios
        [ ] Document loading DSRA data into FGP - Will 50% complete
* [ ] Document RiskProfiler traffic statistics - Anthony

## Demos:
* Anthony - 
* Drew    - 
* Will    - 


## Scrum Notes:

### November 23, 2023

Anthony - Fixing RiskProfiler Bug in FSA outline

Drew - Waiting on Dev MOU feedback

Will - Working in FGP data

### November 28, 2023
Will - Working on FGP documentation, looking into GCDocs for storing templates

Anthony - Working on AWS cloud formation deployment (NRCan/SSC - Cloud)

### November 30, 2023
Will - Finished FGP documentation and posted on dsra processing wiki page

Anthony - Working on AWS cloud formation deployment (NRCan/SSC - Cloud)

### December 5, 2023 

# Deadwood Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - backlogged
    - Follow up on link-checker dead links - add issue to riskprofiler repo  - Anthony
    - [ ] Request Damon walk us through GitHub pages workflow - backlog - Anthony

- [ ] Fix bug with French Language Carousel 'En savoir plus' ([OpenDRR/riskprofiler#118](https://github.com/OpenDRR/riskprofiler/issues/118)) - backlogged - Anthony

- [ ] OpenDRR Traffic Stats ([OpenDRR/opendrr#140](https://github.com/OpenDRR/opendrr/issues/140)):
    - [ ] Stats for Asset Downloads (GitHub) - Anthony

- [ ] Review GitHub LFS costs - Anthony 
- [ ] Add new pages for 13 new DSRA scenarios

## GitHub
- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Drew/Anthony - Backlog
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README   - Drew/Anthony (40-50% done)  - Backlog

## Elasticsearch - Kibana - PostGIS
- [ ] add_data.sh - check and build from local sql dump if present (Backlog) - (Anthony)
- [ ] Run stack build in EC2 full scripted with AWS CLI (Backlog) - (Drew, Anthony) 
    - [ ] test build in podman - (Backlog)

## Data Dissemination
OpenDRR Web Portal (GitHub Pages):
- [ ] Revamp <https://opendrr.github.io/en/> (<https://opendrr.github.io/fr/>) to make them official-looking (especially it is often referred to in GSC slide decks) - Anthony (backlog)
    - [ ] Upgrade to latest GCWeb for Jekyll - Anthony (backlog)
    - [ ] Add proper links and contents - Anthony (backlog)
