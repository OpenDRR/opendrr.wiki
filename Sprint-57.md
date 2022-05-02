### Due by May 12, 2022 (Review on May 12)


## Sprint Goals:
* Finalize views & support edits/revisions
  * PSRA indicator revisions - waiting on Tiegan to merge final edits, we have them in PostGIS, Drew will review and load in ES
    * Additional aggregations for PSRA if needed (Will) - Draft aggregations are completed, need to review with Phil/Tiegan > sprint 56
    * remove ss_regions https://github.com/OpenDRR/model-factory/issues/112 
    * new release v1.4.1

* Publish FGP records (Joost) - waiting on Charles  
  * [x] Send revised data files and MXD's to FGP (Will, Phil)                                
    * [x] Physical Exposure                                                                
    * [x] Social Fabric - Will sent on Feb 11                                               
    * [ ] PSRA - waiting on v1.4.1                                 > sprint 56
    * [x] DSRA 1KM, 5KM, 25KM 
  * [ ] Review revised FGP data layers (Murray, Phil, Tiegan, Joost, Will)             
    * [x] Physical Exposure
    * [x] Social Fabric
    * [ ] PSRA - waiting on v1.4.1 
    * [x] DSRA
  * [ ] Prep legend files (MXD's) for FGP data [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Fabric
    * [ ] PSRA
    * [x] DSRA (Carol)
  * Dependant on model-factory/opendrr-api v1.4.1 
  * Update API endpoints to prod in FGP metadata - Joost

* Security Documentation (Joost) > Sprint 57

* DSRA Dashboards in Kibana (Drew, Damon) - 2/5 done
  * [x] dsra_sim9p0_cascadiainterfacebestfault > sprint 56 Drew
  * [x] dsra_scm7p5_valdesbois                 > sprint 56 Drew
  * [x] dsra_acm7p3_leechriverfullfault        > sprint 56 Damon
  * [x] dsra_idm7p1_sidney                     > sprint 56 Damon
  * [x] dsra_acm7p0_georgiastraitfault
  * [ ] onboard finance Canada - waiting for prod environment

 * GPKG generation via GitHub Actions for release assets opendrr-api (Damon, Anthony) > sprint 57
 * Use of ~XZ-compressed repos~ XZ- or Zstd-compressed release assets to reduce Git LFS data storage and bandwidth usage (Anthony) > sprint 57

* [x] Add DSRA unclipped Hexbin layers to Downloads repo (Damon) - PR pending (Tiegan) ** Done **

* Fully automate riskprofiler static website generation in Docker Wordpress instance (Anthony) 90% done > sprint 57
  * [x] Deploy v1 build of beta.riskprofiler.ca > sprint 56
  * [ ] merge riskprofiler-cms back into riskprofiler > sprint 57

* Generate layer tiles (Joost, Damon, Anthony) - Done with SAUID, all but one CSD done, will work on hex bin layers next.
  * [ ] demo tutorial on tile generation in geo-server (Joost) > sprint 56
  * [ ] add 5km shakemap layer tiles for DSRA shakemaps        > sprint 57 *tentative
  * [ ] add PSRA P/T aggregation levels                        > sprint 57 *tentative


* Document on GitHub EC2 deployment procedure for Openquake runs (Anthony)       > sprint 57
     [ ] - check if there's an existing AMI 
* Document OpenQuake deployment procedure on MacOS Monterey for Murray (Anthony) > sprint 57

## Demos:
* FGP records (Social Vulnerability, DSRA, etc.)(Joost) > sprint 57
* Wordpress container (Anthony)
* GPKG generation via GitHub Actions

***

## Scrum Notes:


### Tuesday May 3 ###

### Thursday May 5 ###

### Tuesday May 10 ###





