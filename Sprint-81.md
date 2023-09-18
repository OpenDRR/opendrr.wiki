Tuesday Sept 5, 2023 - Monday Sept 18th, 2023

# Sprint Goals:

## AWS/Azure Migration and Redeployment
- [ ] Obtain an AWS dev account for gsc-riskprofiler-dev - on hold - Anthony/Drew
- [ ] Run through Arash's deployments scripts - Anthony/Drew
       - in HC riskprofiler-dev account - Anthony/Drew
       - in gsc-riskprofiler-dev - Anthony/Drew - backlog to January
- [ ] Gate-0 Project Gating form (Drew) - on hold

- [ ] Define a transfer strategy for:
                 - Application Code (on Github no transfer required)
                 - Cloud infrastructure code (gccode)
                 - Preserve: Architecture diagrams, Deployment process, VA Scans, Disaster Recovery
                 - Data migration between s3 buckets on different environment

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - backlogged
    * Follow up on link-checker dead links - add issue to riskprofiler repo  - Anthony

- [ ] Add additional DSRA scenarios Drew/Will/Anthony
    * 13 new Scenarios - [x] Vector Tiles     
                       - [x] GeoPackages      
                       - [ ] ES Indices - Drew/Anthony/Will
                       - [ ] Pygeoapi records - Drew/Anthony/Will
                       - [x] Add to release Assets  - Will, Anthony
                       - [x] Scenario Descriptions in need of Translation - Will/Phil  
    * [ ] Request Damon walk us through GitHub pages workflow - backlog - Anthony

- [ ] Fix bug with French Language Carousel 'En savoir plus' ([OpenDRR/riskprofiler#118](https://github.com/OpenDRR/riskprofiler/issues/118)) - backlogged - Anthony
- [ ] OpenDRR Traffic Stats ([OpenDRR/opendrr#140](https://github.com/OpenDRR/opendrr/issues/140)):
    - [ ] Stats for Riskprofiler (AWS) - Anthony/Drew
    - [ ] Stats for Asset Downloads (GitHub) - Anthony
- [ ] RiskProfiler Cloud Bill - investigate resource usage on Dev/Staging - Anthony
- [ ] Review GitHub LFS costs - Anthony 
- [ ] Add new pages for 13 new DSRA scenarios

## GitHub

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Drew/Anthony - Backlog
- [ ] Write GH action to run DeepL and create LISEZMOI files on Changes to README   - Drew/Anthony (40-50% done)  - Backlog

- [ ] General update and review of all README LISEZMOI files and licenses
    - [ ] opendrr-api (Drew)
    - [ ] earthquake-scenarios (Drew)
    - [x] seismic-risk-model (Anthony) - README/LISEZMOI done (PR pending); to figure out where to add French licence.
    - [ ] python-env (Anthony)
    - [ ] riskprofiler (Anthony)

## Elasticsearch - Kibana - PostGIS

* Wiki Document Required data sets for version/subversion release (Drew)
    * [ ] ES indices
    * [ ] pygeoapi config
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* [ ] add_data.sh - check and build from local sql dump if present (Backlog) - (Anthony)
* [ ] Run stack build in EC2 full scripted with AWS CLI (Backlog) - (Drew, Anthony) 
        - [ ] test build in podman - (Backlog)

* [ ] Fix SQL ReadTheDocs Bug - Will 

## Data Dissemination

FGP: 
* [x] PSRA - in progress                                                (Will - Waiting for CIO approval) - sent for review Phil/Tiegan
* [x] DSRA each scenario - adding 4x new scenarios v1.4.3 - in progress (Will)
* [x] DSRA each scenario - adding all 9 scenarios v1.4.4 - in progress  (Will)
* [ ] DSRA each scenario - 13 new scenarios (Will) - ESRI links available, ready to be sent for review - Pending Phil L. review
* [x] NHSL
* [x] Exposure

OpenDRR Web Portal (GitHub Pages):
* [ ] Revamp <https://opendrr.github.io/en/> (<https://opendrr.github.io/fr/>) to make them official-looking (especially it is often referred to in GSC slide decks) - Anthony (backlog)
    * [ ] Upgrade to latest GCWeb for Jekyll - Anthony (backlog)
    * [ ] Add proper links and contents - Anthony (backlog)

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario - Sprint 82 - (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [ ] Updates to API Check during environment migration - Sprint 82 - (Drew/Anthony)

New Datasets
need to add National EP-curves to our supported datasets 
* [x] Add to GitHub Pages download page - Will
        - [x] Curves found in Expected Losses(Forward Sorting Area) and Aggregate Losses (Forward Sorting Area)
        - [x] Pending Tiegan review of https://github.com/OpenDRR/seismic-risk-model/pull/102

## OpenDRR Administrative

* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew)
    * https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios


## Demos:
* Anthony - 
* Drew    - 
* Will    -


## Scrum Notes:

### Thurs Sept 7, 2023

Anthony - AWS Public Sector Symposium Ottawa 2023
        - AWS opening a second Canada region

Will - Meeting with Phil on FGP record approval
     - Fixing documentation bug

Drew - Conference travel starting tomorrow to Sept 18th

### Tues Sept 12, 2023
 
### Thurs Sept 14, 2023

Anthony
- Uploaded release assets for https://github.com/OpenDRR/seismic-risk-model v1.1.0 manually due to GitHub Actions failing (insufficient disk space) - TODO: File an issue/bug report
- Tried to troubleshoot Read The Docs `git clone` repo-not-found issue
- Reviewed and suggested minor (cosmetic) changes to the latest PS MOU draft
- [non-OpenDRR] Start of meeting with Kaz et al. on upcoming PGC 139 network changes: (a) migration from old CentOS 7 servers to new RHEL servers, (b) bastion host
- To do: [non-OpenDRR] Completing the ECR (belatedly), HRG STS Expense Report; find productivity tool(s) for tasks management, etc.
- To do: Ryne (AWS meeting); join Coordinated Exposure Data Network on MS Teams

Will
- Created v1.1.0 release for https://github.com/OpenDRR/seismic-risk-model
- Networked with Phil on FGP records and liquefaction ... Phil
- Attended Coordinated Exposure Data Network (CEDN) meeting, will likely be the contact person for the group (Public Safety)
- Data modelling, reviewing the latest Access database and write notes (e.g. VBA, deciphering some rather complicated MSSQL queries, apparently very difficult to rewrite in PostgreSQL)
