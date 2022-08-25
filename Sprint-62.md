### Started July 11, 2022; Due by August 18, 2022 (Review on August 22, 2022)

# Sprint Goals:

## RiskProfiler

* RiskProfiler QA/QC script (Drew)
   - [ ] Integrate Lighthouse check                          - Drew
   - [ ] Investigate WCAG Compliance                         - Drew
       *  NRCan has an internal resource - Joost
       *  Waiting on French pages
       *  Run on English Pages
   - [ ] Link-checker in gh-actions - riskprofiler repo      - Drew/Damon
       * Follow up on link-checker dead links 
   - [ ] Deploy H7 Static Site Final User Engagement version - Anthony
   - [ ] Create list of known issues                         - Damon

* User engagement

* Move riskprofiler-cms code, issues, content etc. to riskprofiler (Anthony) > backlog Hard deadline before October release

* Review remaining translations (Drew, Joost, Phil)

* Fully automate riskprofiler static website generation in Docker WordPress instance (Anthony)
  * [ ] Document deployment process, see [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website#h7-riskprofiler) (80% complete)
  * [ ] Tutorial with someone else running static site generation workflow
  * [ ] Share with CCMEO 



## ElasticSearch - Kibana - PostGIS

* v1.4.3 updates (Will)
    * 900913 hexgrids (possibly a nice to have - consider push to v1.4.4) 
    * Create v1.4.3 ES indices and dump to S3 (Drew)   
                        
* Document Required data sets for version/subversion release (Drew) 
    * ES indices
    * pygeoapi config 
    * vector tiles (Damon/Anthony) 
    * https://github.com/OpenDRR/riskprofiler/wiki/RiskProfiler-Datasets/

* Test AWS CLI script to build opendrr-api docker-compose build and dump db to S3 bucket (Anthony/Drew)
* Contract for pygeoapi versioning (Drew/Joost)                                                         > Sprint 63

* Break up add_data.sh ([#214](https://github.com/OpenDRR/opendrr-api/issues/214))
   * Determine persistent storage of pre-PSRA/DSRA db dump (Anthony/Drew/Will)
      - pre-PSRA/DSRA version on S3
      - 2 Gb versioned release assets chunks
   * Consider splitting db dump by schema 
   * break up into PSRA-DSRA dependencies and actual PSRA/DSRA processing
   * add config parameters for processing PSRA(true/false) and DSRA(named scenarios)

* DSRA Dashboards in Kibana (Drew, Damon)
  * [ ] DFC troubleshoot WebGL error in Kibana maps (Drew/Arash)
  * [ ] DFC examples in code for direct data access via PyGeoAPI - wiki or python notebook

## Data Dissemination

* Publish FGP records (Joost) - waiting on Charles
  * [ ] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure - To be released alongside social fabric
    * [x] Social Fabric     - Will sent on Feb 11
    * [ ] PSRA              - waiting on changes to seismic risk index         > sprint 62
    * [x] DSRA 1KM, 5KM, 25KM - DG signoff pending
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
  * might be able to unblock with changes to add_data.sh - using db dump instead of building from scratch

* Generate layer tiles (Joost, Damon, Anthony) - Done with SAUID, all but one CSD done, will work on hex grid layers next.
  * List of v1.4.3 vector tiles:                                     
    - Document vector tile generation workflow with comprehensive list of source data  (Damon/Anthony/Joost) 
    - PSRA aggregations Sauid/CSD hexgrid (at all resolutions)
    - 900913 priority (4326 if time remaining)

  * [ ] Automate vector tiles for DSRA scenarios (Possible for 3857, Investigating if possible for 900913 & 4326 (Damon, Anthony)                                                                   
         * document and report bug to [GDAL](https://github.com/OSGeo/gdal) 
  * [ ] Automate vector tile backup on GitHub and serve the vector tiles on GitHub Pages (10GB limit)   (Anthony)
  * [ ] Create 3857   Hexgrid geometries                                        (Will)


## OpenDRR Administrative

* Security Documentation (Joost) - pending Director signoff
    * FGP CSV document
* Use of compressed release assets to reduce Git LFS data storage and bandwidth usage (Anthony) > sprint 62

* Document Process for adding new DSRA scenario in earthquake-scenarios Wiki             (Damon, Drew, Will, Anthony)
    * Very early draft started at [earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios](https://github.com/OpenDRR/earthquake-scenarios/wiki/Process-for-adding-new-DSRA-scenarios)

***

## Demos:

* Simplified procedure to update RiskProfiler website from H7 (Anthony)

***

## Scrum Notes:
### July 19
Damon
* Vector tiles

Anthony
* 900913

Will
* 900913 boundaries repo
* 900913 model factory

### August 2
Damon
* Vector tiles, investigating some issues

Anthony
* 900913, testing boundaries.backup, github actions processes

Will
* waiting on Anthony's edit for add_data.sh for boundaries, sql scripts ready to test on newest model_factory test

### August 9
Anthony
* New OpenDRR/boundaries-db repo for the sole purpose of storing the PostgreSQL database dump (7-Zip 2000 MiB multi-volumes split into 100 MiB chunks), and
* Updated add_data.sh etc. to import the database from OpenDRR/boundaries-db
* New private repo OpenDRR/earthquake-scenarios-2022-jrimando-google-drive
* TODO: Put up initializations/ files
* TODO: Generate static web pages (in beta) for RiskProfiler from H7's 2022-07-26 version

Will
* tested new build opendrr-api/model-factory, 1st build failed @DSRA, 2nd build successful up to db build. Didn't test postgis to ES but no changes since 1.4.3
* current build incorporates 900913 postgis to ES as default, and if we do want to add _4326 hexgrids, will need to add additional scripts to incorporate
* TODO: review new db, make edits if nessessary
* TODO: create db backup, and pre dsra/psra backup

### August 11

Anthony
* Put up initializations/ files on OpenDRR/earthquake-scenarios-2022-jrimando-google-drive
* TODO: Generate static web pages (in beta) for RiskProfiler from H7's 2022-07-26 version

### August 16

Anthony
* Create GitHub workflows (named sync.yml) automate the pulling of updates of OpenDRR/h7-framework and OpenDRR/h7-riskprofiler repos from H7
* TODO: Create GitHub workflow sync.yml for OpenDRR/riskprofiler-cms too ([#8](https://github.com/OpenDRR/riskprofiler-cms/issues/8))
* TODO: Generate static web pages (in beta) for RiskProfiler from H7's 2022-07-26 version

### August 23

Damon
Struggling to get Docker Volumes working with GeoServer
Still Creating Sauid Tiles
GitHub Pages in NHSL Repo (PR from May)

Anthony
Simplifying process of updating RiskProfiler - almost all automatic
Looking at updating python .env file

Drew
Just back from leave - catching up on emails
Looking into inconsistencies in RiskProfiler maps and plots

### August 25

Anthony:
* working on OpenDRR/python-env, see https://github.com/OpenDRR/python-env/compare/v1.2.2...master:
add Super-Linter action; Update README.md; refresh docker-publish.yml to fix error with Docker image signing
preparing for v1.2.3: wanting to add neovim and procps; install newer git and git-lfs packages, and maybe replace p7zip with the newer 7zip package (awaiting the latter's acceptance into bullseye-backports to which I uploaded 2 days ago: https://ftp-master.debian.org/backports-new.html)
* to push the Debian 11 based debian-bullseye branch soon.
Responded to Tia Wong (and Phil Evans) at https://github.com/OpenDRR/riskprofiler/issues/31:
Gist: thanks for adding &region=CA, but you also need to add &hl=en just as 
[@William Chow](https://nrcanrisk.slack.com/team/USFBJBXUN)
 discovered.
Belatedly (sorry!) shared 
[@Joost van Ulden](https://nrcanrisk.slack.com/team/USCMD54TW)
’s sharing of https://maps-cartes.services.geo.ca/server2_serveur2/rest/services/BaseMaps as an alternative to Google basemap, especially for its ability to "load the placename labels (e.g. municipal) on top of the data."

Damon:
Some work on NHSL - Link update

Drew:
Investigating discrepancy between ES Charts and Vector Tile values