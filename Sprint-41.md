### Due by September 9th, 2021

Scrums: [Aug 31](#tuesday-august-31-2021) | [Sep 2](#thursday-september-2-2021) | [Sep 7](#tuesday-september-7-2021)

## Sprint Goals:
* Finalize views & support edits/revisions (Will)
  * hex bin queries for all NHSL's and put in ES (Will, Drew) - still needs to be pushed to PostGIS  > Sprint 42
       * https://github.com/OpenDRR/opendrr-data-store/issues/49
  * ~update/revise physical exposure~
       * https://github.com/OpenDRR/opendrr-data-store/issues/53
       * https://github.com/OpenDRR/openquake-inputs/issues/15
  * QA/QC for DSRA indicators (Will w/ Tiegan) > Sprint 42
       * https://github.com/OpenDRR/opendrr-data-store/issues/54
* Publish FGP records (Joost)
  * [x] Send revised data files and MXD's to FGP (Will, Phil)
    * [x] Physical Exposure - waiting on updates before pushing changes to Charles at FGP
    * [x] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
  * [ ] Review revised FGP data layers (Murray, Phil, Tiegan, Joost, Will)
    * [ ] Physical Exposure
    * [ ] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
  * [x] Prep indicator tables (next to final) for FGP documentation resources (Murray, Phil, Joost)
  * [ ] Fitness for purpose statement (Phil) DRAFT for Murray & Tiegan [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Disclaimer (Phil) [See issue](https://github.com/OpenDRR/opendrr-platform/issues/74)
  * [x] Prep legend files (MXD's) for FGP data (Phil) [See issue](https://github.com/OpenDRR/data/issues/24)
    * [x] Physical Exposure
    * [x] Social Vulnerability
    * [ ] Multi-Hazard
    * [ ] PSRA
* Final run of the national model (PSRA) (Tiegan) - in progress  > Sprint 42
* Kibana sample visualizations (Drew) - seeking input from others, 5 done  > Sprint 42
* Draft Exposure OpenFile, discussion and validation sections (Phil) - almost done, final review next week  > Sprint 42
* OpenDRR API pipeline tweaking (Anthony's backlog):
    * Flexible CSV header loading and verification (Anthony, 50% complete?)  [Issue model-factory#53](https://github.com/OpenDRR/model-factory/issues/53)  > Sprint 42
    * GitHub Actions for CI (Anthony)  > Sprint 42
    * Pipeline optimization (Anthony)  > Sprint 42
    * Migrate from Backblaze to S3 (Anthony, 50% complete?)  > Sprint 42
* ~Revised SCM to Stephen and Arash - gather feedback (Joost) - Joost to set up meeting this week with Stephen and Arash~
* Update add_data.sh - ES loading refactoring (Drew, Anthony, Damon) - We need a user story for this with tasks  > Sprint 42
* ~Bilingual support for scenario metadata pages in data repo (Damon) [See issue](https://github.com/OpenDRR/data/issues/57)~
* ~Add bilingual support for pygeoapi - (Joost) [See issue](https://github.com/OpenDRR/pygeoapi/issues/10)~
* ~Convert JSON to YML in data repo - (Damon) [See issue](https://github.com/OpenDRR/data/issues/56)~
* Automatic milestones (Anthony) - some progress  > Sprint 42

## Demos:
* ~Github pages (Damon)~
* ~Kibana demo (Drew)~
* ~Automatic milestones (Anthony)~
* ~pygeoapi bilingual and CQL support (Joost)~
* Pipeline optimization overview (Anthony) > Sprint 42 (?)
* 

***

## Scrum Notes:

### Tuesday, August 31, 2021

* Damon
  * finished the initial conversion JSON > YAML
  * working on bilingual GitHub pages for DSRA

* Will
  *  working revisions for DSRA indicators
  * Hazus meeting yesterday

* Drew
  * reviewing progress on add-data.sh
  * considering OpenQuake training

* Joost
  * working on pygeoapi bilingual support
  * prepping deck for GEM Steering Committee meeting
  * set up meeting with AWS security team to walk through Phase 2 revision of SAAR/SCTM

* Anthony
  * Learned about XSLT from two YouTube videos ([1](https://www.youtube.com/watch?v=BujLy71JY1k), [2](https://www.youtube.com/watch?v=W--Yhp0m35A)), went through the tutorial in Google Chrome (supports XSLT 1.0).
    * Installed [Saxon-HE](http://saxon.sourceforge.net/) (`apt install libsaxonhe-java`) and got the XSLT 2.0 script for MEI to LilyPond conversion at https://github.com/rettinghaus/MEILER to work.  Hope this knowledge will help with AsciiDoc → DocBook → PDF conversion if necessary.
  * Explored [IBM Watson's speech-to-text offering](https://www.ibm.com/cloud/watson-speech-to-text/pricing): 500 minutes for free every month.  Will check out Azure's and Google's offerings too.
  * [Non-OpenDRR] Debian Go Packaging Team:
    * Inquired why Debian Go CI/CD on Salsa (GitLab) not working; fortunately, it has been mostly dealt with by a fellow Debian developer; merged his documentation updates into https://go-team.pages.debian.net/ci.html
    * Re-read Michael Stapelberg's blog post titled [https://michael.stapelberg.ch/posts/2019-03-10-debian-winding-down/ Winding down my Debian involvement (2019)].  I am lamenting too.
    * Updated [workflow changes](https://go-team.pages.debian.net/workflow-changes.html) to reflect that Michael's proposals have been implemented circa early 2020.
  * Add random brainstorming ideas and AsciiDoc → HTML and PDF solutions to [[Pathways Paper]]

### Thursday, September 2, 2021

* Anthony
  * Some brainstorming on the Pathways paper and looking at ASCIIDoc into HTML and PDF
  * Continue with ASCIIDoc research
  * Continue with milestones GitHub CLI scripts
* Damon
  * data repo work completed for now,  some translation still needed
  * looking at GeoJSON maps translations
* Drew
  * yesterday dashboard demos, well received, they will reach out to us to share how we did this
  * OpenQuake training for the next couple of weeks
  * looking into add-data.sh again
  * will create repo for Kibana saved objects
* Will
  * revising DSRA indicators
  * revisions for PSRA
  * will get back to the hex bin layers
* Joost
  * still working pygeoapi updates
  * finishing up some HR paperwork
  * FGP security team team meeting in afternoon to review Phase 2 SAAR/SCTM

### Tuesday, September 7, 2021

* Will
  * revising DSRA indicators - more revisions on some more indicators, .ini needs to be updated for DSRA outputs. Displaced household / shelter calculations require more investigation.  Meeting w/ others to follow up tomorrow and next steps.

* Damon
  * Framework for French geoJSON is finished
  * Working on automating translations for earthquake scenario descriptions, and streamlining data repo JS and CSS

* Drew
  * Attending GEM OpenQuake training (Sept 6,8,9,14 & 16 6am-9am) Might miss next 3x scrums unless they finish early. Will update the wiki
  * Picking up updates to add_data.sh - revised DSRA source repo, no more prov/territory indexes in ES, changes to hexbins 
  * More changes to DSRA processing to be defined by Tiegan/Will

* Anthony
  * Looking at Python-based [Textual](https://github.com/willmcgugan/textual) and [Rich](https://github.com/willmcgugan/rich), and Go-based [Glow](https://github.com/charmbracelet/glow) and [Glamour](https://github.com/charmbracelet/glamour) as TUI (Text User Interface); determining whether these are feasible and cross-platform enough for future helper CLI tools
  * Inspired by Drew, signed up for GEM OpenQuake training for January 2022
  * [Debian Go Team] Packaged gh (GitHub CLI) dependencies; trying [Glamour](https://github.com/charmbracelet/glamour) to improve Markdown-to-text rendering for dh-make-golang; Go 1.15 to Go 1.16 transition

* Joost
  * working on pygeoapi provider bug
  * reviewing PR's
