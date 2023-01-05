Tuesday, November 15, 2022 – Thursday, December 8, 2022

# Sprint Goals:

## RiskProfiler
- [ ] Link-checker in gh-actions - riskprofiler repo - Drew/Damon
       * Follow up on link-checker dead links - add issue to riskprofiler repo 

- [ ] French Language Translation - Drew/Anthony
       * Investigate if this is feasible or if we should task H7 - In progress waiting on procurement
   
- [ ] Add additional DSRA scenarios Drew/Will/Anthony
       * wait for opendrr-api/model-factory v1.4.4 - blocked by issue-236 (https://github.com/OpenDRR/opendrr-api/issues/236) - Drew
       * request Damon walk us through the branch workflow 
       * Discuss with H7 on Friday - Done
***


- [ ] Document deployment process, see [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website#h7-riskprofiler) (80% complete) - Anthony
     * defer to french language deployment

- [ ] Tutorial with someone else running static site generation workflow - Anthony
     * defer to french language deployment

- [ ] Replace RiskProfiler SVG image in top left page - Anthony

## GitHub

- [ ] Run GH action to check for French READMEs (LISEZMOI) and open issue if missing - Damon/Drew
- [ ] Write GH action to run DEEPL and create LISEZMOI files on Changes to README    - Drew (40-50% done) 

- [ ] General update and review of all README files and licenses 
- [x] Boundaries v1.5 PR (Will)

## ElasticSearch - Kibana - PostGIS

* Document Required data sets for version/subversion release (Drew) 
    * [ ] ES indices - Sprint 65
    * [ ] pygeoapi config  - Sprint 65
    * [ ] vector tiles (Damon/Anthony)  - Sprint 65
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* DSRA Dashboards in Kibana (Drew)
    * [ ] Open up comms with DFC again

* Fix add_data.sh bug - single source for DSRA repo (Drew Anthony)

* Run stack build in EC2 full scripted with AWS CLI (Drew)

## Data Dissemination

FGP: 
* [ ] PSRA - in progress                   (Will - follow up w/ Joost)
* [ ] DSRA each scenerio - in progress     (Will - follow up w/ Joost) 
* [x] NHSL
* [x] Exposure

Github pages for new DSRA scenarios
* [ ] Add new github page for each DSRA scenario

## OpenDRR Administrative

* - [x] Security Documentation (Drew) - Follow up with Joost

* - [ ] Document Process on how to add new DSRA scenario (Anthony, Drew, Will, Damon)

***

## Demos:
Drew    - DEEPL GH Action for READMEs
Anthony - Wordpress static demo
        - Findings on WP website structure, how to fix FR pages


## Scrums:

### Thursday, November 17, 2022

Anthony - some progress on translation, probably better left to H7's hands

Will - added issue for opendrr-api bug ([#236](https://github.com/OpenDRR/opendrr-api/issues/236))

Drew - some progress on DeepL GH action.

### Tuesday, November 22, 2022

Will:
* to follow up with Joost to meet up with Drew and Joost on FGP some time next week
* started preparing the new scenarios (for SCRS?) for FGP; finished English section, but 
* some of the layers need to be translated into French
* also: other work, e.g. on surfacial data model, on Python

Anthony:
* found where the "infinite content loop" is happening in current RiskProfiler WordPress code; suspect to be some misconfiguration between WPML and ACF (Advanced Custom Fields) plugins; got some of the French pages to show more normally, but will stop experimenting.

### Thursday, November 24, 2022

Anthony:
* repied Nicky email re: Sahar seeking help on downloading scenario data for a municipality to inform the community HRVA

Will:
* continued to work on scenarios (esp. French) for ESRI (?) for FGP

Damon:
* follow-up on Nicky's email

Discussion on possibility/feasibility of Excel download for municipality

### Tuesday, November 29, 2022
Drew: 
working on README translation
Broken link issue PSRA Downloads - pointing to our old github downloads page

Will:
prepare mxd layers for FGP. 9 layers ready
PR for v1.4.4 bug

Anthony:
temporary workaround redirect from old link
permanent workaround in the next riskprofiler update
fixing issue with security scanners

December 6, 2022
Drew:
Working on README translation


Anthony: 
Manually contacting website safety organizations - slowly unblocking sites 

Will:
Updating FGP records - technical issue with FGP
Finish FGP record draft today

## Review:

~~Thursday, December 8, 2022~~ Monday, December 12, 2022
