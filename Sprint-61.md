### Due by Jul 7, 2022 (Review on Jul 7)

# Sprint Goals:

## RiskProfiler

* RiskProfiler QA/QC script (Drew)
   - [ ] Integrate Lighthouse check                          - Drew   > Sprint 62
   - [ ] Investigate WCAG Compliance                         - Drew   > Sprint 62
       *  NRCan has an internal resource - Joost
       *  Waiting on French pages
       *  Run on English Pages
   - [x] Link-checker in gh-actions - riskprofiler repo      - Drew/Damon **Done**
   - [x] Deploy H7 Static Site v2022/06/27                   - Anthony    **Done**
   - [ ] Deploy H7 Static Site Final User Engagement version - Anthony   > Sprint 62

* Phil/Phil/Julie PSRA Meeting on MVP RiskProfiler Visualizations for user engagement **Done**

* Move riskprofiler-cms code, issues, content etc. to riskprofiler (Anthony) > backlog Hard deadline before October release

* Review remaining translations (Drew, Joost, Phil)  > Sprint 62

* Fully automate riskprofiler static website generation in Docker WordPress instance (Anthony)  > Sprint 62
  * [ ] Document deployment process  80% complete
  * [ ] Share with CCMEO 


## ElasticSearch - Kibana - PostGIS

* v1.4.3 updates (Will)                                                    **Done**
    * Add empty CSDs                                                       **Done**
    * Updates to Seismic Risk index calculations                           **Done**
    * 900913 hexgrids (possibly a nice to have - consider push to v1.4.4)  > Sprint 62
* Document Required data sets for version/subversion release               > Sprint 62
    * ES indices
    * pygeoapi config
    * vector tiles
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* Test AWS CLI script to build opendrr-api docker-compose build and dump db to S3 bucket (Anthony/Drew) > Sprint 62
* Contract for pygeoapi versioning (Drew/Joost)                                                         > Sprint 62

* Break up add_data.sh ([#214](https://github.com/OpenDRR/opendrr-api/issues/214))                      > Sprint 62
   * Determine persistent storage of pre-PSRA/DSRA db dump
   * break up into PSRA-DSRA dependencies and actual PSRA/DSRA processing
   * postgis dump for pre-PSRA/DSRA database build (versioned)
   * add config parameters for processing PSRA(true/false) and DSRA(named scenarios)


* DSRA Dashboards in Kibana (Drew, Damon)
  * [x] DFC Kibana Dashboard Workshop, June 30 (Investigate training contract with Elastic) (Drew)      **Done**

## Data Dissemination

* Publish FGP records (Joost) - waiting on Charles
  * [ ] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure - To be released alongside social fabric
    * [x] Social Fabric     - Will sent on Feb 11
    * [ ] PSRA              - waiting on changes to seismic risk index         > sprint 62
    * [x] DSRA 1KM, 5KM, 25KM
  * [ ] Review revised FGP data layers (Murray, Phil, Tiegan, Joost, Will)
    * [x] Physical Exposure
    * [x] Social Fabric - Waiting on release of supporting publication
    * [ ] PSRA  - waiting on changes to seismic risk index                     > sprint 62
    * [x] DSRA
  * [ ] Prep legend files (MXD's) for FGP data [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Fabric
    * [ ] PSRA - French language legends in progress                           > sprint 62
    * [x] DSRA (Carol)
  * Update API endpoints to prod in FGP metadata - To be released in October - Joost

* GPKG generation via GitHub Actions for release assets opendrr-api (Damon, Anthony) > Blocked
  * Blocked by diskspace limits on GitHub Actions - Stack need to be optimized for disk usage - Blocked
  * might be able to unblock with changes to add_data.sh

* Generate layer tiles (Joost, Damon, Anthony) - Done with SAUID, all but one CSD done, will work on hex grid layers next.
  * List of v1.4.2 vector tiles:
    - expected_loss **Done**
  * List of v1.4.3 vector tiles:                                              > sprint 62
    - PSRA aggregations Sauid/CSD hexgrid (at all resolutions) 
    - 900913 priority (4326 if time remaining)

  * [ ] Automate vector tiles for DSRA scenarios (Possible for 3857, Investigating if possible for 900913 & 4326 (Damon, Anthony)                                                                      > Sprint 62
         * document and report bug to [GDAL](https://github.com/OSGeo/gdal)
  * [ ] Automate vector tile backup on GitHub and serve the vector tiles on GitHub Pages (10GB limit)   (Anthony) > Sprint 62

  * [ ] Create 3857   Hexgrid geometries                                        (Will)  > Sprint 62


## OpenDRR Administrative

* Security Documentation (Joost)                                                   **Done**
    * FGP CSV document
* Use of compressed release assets to reduce Git LFS data storage and bandwidth usage (Anthony) > sprint 62

* Document Process for adding new DSRA scenario in earthquake-scenarios Wiki             (Damon, Drew, Will, Anthony) > sprint 62
    * Very early draft started at [earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios](https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios)

## Demos:

* Changes to add_data.sh                            - Drew
* New Eq risk index calcs in SQL                    - Will
* Lighthouse check and WCAG Compliance: RiskProfler - Drew
* Linkchecker gh actions                            - Damon 

***

## Scrum Notes:

### Tuesday June 28 ###
Damon - PR in for link-checked action
      - Starting DSRA documentation 

Will  - working on v1.4.3 - added missing csds, working on PSRA seis risk index

Anthony - working on static site export, new PSRA page needs fixing

Drew - HR stuff 
     - PSRA loss curves query 

### Thursday June 30 ###
Damon - Github action - linkchecker ton of dead links

Anthony - finished static site build 
        - Still waiting on AWS access 
        - looking into adding static build version number

Will - Working on v1.4.3 started build yesterday
     - waiting for Phil to get back on specific thresholds 
     - reviewing TH Canada-srm paper

Drew - Loss curve query
     - Need to add FSA polygon index
     - Kibana Workshop with DFC
     - link checker PRs


### Tuesday July 5 ###

Damon - Vector tile generation action

Anthony - Clean up local files

Will - Revised agg levels for seis risk index
     - creating v1.4.3 gpkg 
     - v1.4.3 PR update coming soon
     - PSRA translations

Joost - security documentation

Drew - review sec doc
     - FSAs 
     - reviewing TH paper
     - HR Misc tasks
     - Starting QC process with Carol
     






