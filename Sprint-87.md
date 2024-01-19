Monday, December 11, 2023 - Thursday, January 18, 2024

# Sprint Goals:

## AWS Migration and Redeployment
- [x] Obtain an AWS dev account for gsc-riskprofiler-dev - Anthony/Drew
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
- [ ] Investigate whole environment cloning or reassignment?
- [ ] Project Intake form (Drew, Anthony)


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
* [ ] Fix "en" and "fr" tags - Anthony
    > "en"=>"M9.0 Cascadia Full Rupture Subduction Earthquake (BC)", "fr"=>"M9,0 rupture complète de la faille de Cascadia (C.-B.)"

GitHub pages for new DSRA scenarios
* [ ] Add new GitHub page for each DSRA scenario - (Anthony, Will)

DSRA Scenario Names:
* Fix DSRA Scenario Names (Anthony) 
    * [ ] Updates to API Check during environment migration - (Drew/Anthony)

## OpenDRR Administrative
* [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will)  
    https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios
    - [x] Document loading DSRA data into FGP - Will 50% complete
* [ ] Document RiskProfiler traffic statistics - Anthony

## Demos:
* Anthony - CloudFormation stack deletion
* Drew    - 
* Will    - CGM Surficial and ArcPy automation


## Scrum Notes:

### December 14, 2023

### December 19, 2023

### December 21, 2023

### December 28, 2023

Anthony - Followed up with VRRC landing page:
- incorporated some page updates/fixes from Melanie and Yannick
- Started https://github.com/Volcano-Risk-Reduction-in-Canada/chis-website-preview which uses HTTrack (website copier) to change PHP output to static website with some fixup so that website preview can be hosted on GitHub Pages, e.g. <https://volcano-risk-reduction-in-canada.github.io/chis-website-preview/volcano-volcan/risk-reduction-des-risques-en.html>.  Still need to fix README.md etc.

### January 2, 2024

Anthony - Submitted more pull requests to CHIS website (at Charles Blais’s private repo):
- Replace ${var} (deprecated in PHP 8.2) with {$var}, compatible with PHP 5 ([branch](https://github.com/Volcano-Risk-Reduction-in-Canada/chis-website/tree/fix-deprecation-warnings-in-php8.2-and-up))
- Remove empty line(s) before `<!DOCTYPE html>` ([branch](https://github.com/Volcano-Risk-Reduction-in-Canada/chis-website/tree/remove-empty-lines-before-DOCTYPE-html))
- Update URLs to NRCan-RNCan website ([branch](https://github.com/Volcano-Risk-Reduction-in-Canada/chis-website/tree/update-urls-to-nrcan-rncan-website))
- (Attempt to) fix WCAG compliance issues with the SVG figures by including all the text in `<img alt="...">` attribute ([commit a4d0077](https://github.com/Volcano-Risk-Reduction-in-Canada/chis-website/commit/a4d007777a14d63b88e6bda19f493c45d075b351)) and tested with screen readers. Thanks to Charles for catching WCAG compliancy issues!
- [Replace U+F0A7 (PUA) with U+25AA in Fig-1-VRR-{en,fr}.svg](https://github.com/Volcano-Risk-Reduction-in-Canada/chis-website/commit/b7c3708d7b589d2786ba5e5f2c917a1ce64d38fc) (black square bullets were not displayed correctly on devices without Wingdings font installed)

### January 4, 2024

Anthony
- Started connecting with <abbr title="Business Relationship Management">BRM</abbr> for guidance on SA&A and ATO renewal for OpenDRR RiskProfiler.
- Evaluating Cloud Costs

Will
- No major updates
- Updating documentation, French Translation on Github

Drew
- Supporting Ellen with needed SA&A info
- Looking into TBIPS resources for AWS redeployment if needed

### January 9, 2024
Will
- Working on other projects
- Meeting with Anthony to walk through Github Pages

Drew
- Reached out AWS Dev environment 
- Following up Ellen CIOB Project Management Office

Anthony
- Opening dialogues with Ellen Dickson/BRM PMO intake
- 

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
