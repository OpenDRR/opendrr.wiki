Monday, January 22, 2024 - Thursday, February 2, 2024

# Sprint Goals:

## AWS Migration and Redeployment
- [x] Obtain an AWS dev account for gsc-riskprofiler-dev - Anthony/Drew
- [ ] Obtain an AWS staging account for gsc-riskprofiler-dev - Anthony/Drew
- [ ] Run through Arash's deployments scripts - Anthony/Drew
    - in fgp-riskprofiler-dev - Anthony/Drew
      - [ ] VPC
      - [ ] Route 53
      - [ ] CloudFormation
      - [ ] Manual API configuration
    - in gsc-riskprofiler-dev - Anthony/Drew
      - [ ] VPC
      - [ ] Route 53
      - [ ] CloudFormation
      - [ ] Manual API configuration
- [ ] Investigate whole environment cloning or reassignment?
- [ ] Project Intake form (Drew, Anthony)
- [ ] Follow up with NRCan IM/IT intake (Drew, Anthony)

## RiskProfiler
- [ ] Add additional DSRA scenarios Drew/Will/Anthony
    * 13 new Scenarios 
        - [x] Vector Tiles     
        - [x] GeoPackages      
        - [x] ES Indices - Drew/Anthony/Will
        - [ ] Pygeoapi records - Drew/Anthony/Will
        - [x] Add to release Assets  - Will, Anthony
        - [x] Scenario Descriptions in need of Translation - Will/Phil  
        - [ ] add to riskprofiler - Anthony
- [x] Wrong line color on Probabilistic FSA Exceedance Curve ([OpenDRR/riskprofiler#121](https://github.com/OpenDRR/riskprofiler/issues/121))
    - [x] Fix in static site files
    - [ ] Fix in WordPress
- [ ] RiskProfiler map glitch on Chrome on iPad ([OpenDRR/riskprofiler#122](https://github.com/OpenDRR/riskprofiler/issues/122))
    - [ ] investigate - 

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
Github Pages Earthquake Scenarios Page:
* [ ] Fix "en" and "fr" tags - Anthony ([OpenDRR/earthquake-scenarios#84](https://github.com/OpenDRR/earthquake-scenarios/issues/84))
    > "en"=>"M9.0 Cascadia Full Rupture Subduction Earthquake (BC)", "fr"=>"M9,0 rupture complète de la faille de Cascadia (C.-B.)"

GitHub pages for new DSRA scenarios
* [ ] ~~Add new GitHub page for each DSRA scenario~~ Enter epicentre and extents for each of the new DSRA scenarios (JavaScript) - (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [ ] Updates to API Check during environment migration - (Drew/Anthony)

## OpenDRR Administrative
* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will)  
    https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios
    - [x] Document loading DSRA data into FGP - Will 50% complete
* [x] Document RiskProfiler traffic statistics - Anthony

## Demos:
* Anthony - Wordpress on EC2
* Drew    - Pygeoapi config for new earthquake scenarios
* Will    - 


## Scrum Notes:

### Tuesday, January 23, 2023
Anthony:
- Updated RiskProfiler traffic stats up to January 22, 2024, and expanded README.md to include instructions on how to view and update the web analysis reports
- OpenDRR/earthquake-scenarios [PR #89: gh-pages: Fix scenario titles by using scenario.title[page.lang]](https://github.com/OpenDRR/earthquake-scenarios/pull/89); fixes [#84](https://github.com/OpenDRR/earthquake-scenarios/issues/84)
- Trying to migrate from local copy of GCWeb theme to `remote_theme: wet-boew/gcweb-jekyll`; using https://github.com/CanFlood/canflood.github.io as guide. Special thanks to @auxonic Eric Goodwin’s NRCan GCWeb Jekyll site template at <https://github.com/NRCan/gcweb-jekyll-demo>
- To start exploring a concise way of inputting the epicentres and extents for each DSRA scenarios on GitHub Pages
- To resume exploring storing vector map tiles on GitHub (<https://github.com/riskprofiler-ca>)

### Thursday, January 25, 2024

### Tuesday, January 30, 2024





# Deadwood Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - backlogged
    - Follow up on link-checker dead links - add issue to riskprofiler repo  - Anthony
    - [ ] Request Damon walk us through GitHub pages workflow - backlog - Anthony

- [ ] Fix bug with French Language Carousel 'En savoir plus' ([OpenDRR/riskprofiler#118](https://github.com/OpenDRR/riskprofiler/issues/118)) - backlogged - Anthony

- [ ] OpenDRR Traffic Stats ([OpenDRR/opendrr#140](https://github.com/OpenDRR/opendrr/issues/140)):
    - [ ] Stats for Asset Downloads (GitHub) - Anthony

- [ ] Review GitHub LFS costs - Anthony 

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
