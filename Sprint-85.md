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
* Anthony - GoAccess logs
* Drew    - No Demo
* Will    - Also No Demo


## Scrum Notes:
### November 9, 2023
Anthony - 
- Learning about GoAccess IP address anonymization and NRCan’s policy on this topic; see Web Analytics section on <https://natural-resources.canada.ca/terms-and-conditions/10847>
- Password authentication of static HTML pages
    - AWS Amplify? AWS CloudFront Functions? and AWS Lambda@Edge?
    - Limit range of IP addresses like how it was done for dev, staging, and Kibana
- Use something like [StatiCrypt](https://github.com/robinmoisson/staticrypt) or [PageCrypt](https://github.com/MaxLaumeister/PageCrypt or https://github.com/Greenheart/pagecrypt) which both use W3C’s [Web Cryptography API](https://en.wikipedia.org/wiki/Web_Cryptography_API) for client-side password encryption?
- [https://github.blog/changelog/2021-01-21-access-control-for-github-pages/ Access control for GitHub Pages - The GitHub Blog] (only available for GitHub Enterprise Cloud customers?)
- Does this still work? [Securing Site That Runs on Github Pages With JSON Backend In Private Repository | Kin Lane](https://kinlane.com/2013/10/15/securing-site-that-runs-on-github-pages-with-json-backend-in-private-repository/) (from 2013)

Will - No updates

Drew 

### November 14, 2023
Anthony - Use [PageCrypt](https://github.com/Greenheart/pagecrypt)

Will - Started documenting FGP process.

Drew 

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
