Hi all, as discussed last week let us set aside some time to brainstorm what we require of a public presence for our datasets on GitHub.

# Attendees
- M. Journeay
- D. Rotheram
- W. Chow
- J. van Ulden

# Proposed agenda

1. Establish the goal
2. Enumerate the high level requirements as user stories
3. Review status of IP release
4. Determine least effort format for FGP ingest and to support baseline dissemination

# Minutes

1. **Goal**: Streamline access to published assets managed in GitHub
 - Users not experienced with GitHub
 - Search discovery (browse, read documentation, visualize data, download/access)
 - Website oriented
 - Community engagement component (TBD): guideline series on how to use the products (could exist here...), training materials such as videos, support for a community of practice
    - UNISDR has developed a Community Engagement module that we could use (https://www.preventionweb.net/english/professional/networks/)
 - Principle: transparency, provinance
 - Principle: [FAIR](https://libereurope.eu/wp-content/uploads/2017/12/LIBER-FAIR-Data.pdf)
 - Move assets in private repo(s) into a public repo.
 - Is the the canonical source?
 - Could be nested pages, linking to other repo(s)
 - Could live under opener-platform repo

2. **High-level requirements as user stories**

 - as a general public member (e.g. community planner) I would like to have a single source for published assets so that I don't need to search for them or browse repo(s)
 - as a programmer/analyst at a provincial/territorial/municipal agency I would like to have access to the documentation so that I can understand and replicate the workflows in my jurisdiction (e.g. GEM colleagues that want to replicate the stack/workflow/indicators)
 - as a risk analyst I would like to evaluate model outputs and trace back to model inputs for review and validation
    - documentation critical
    - links to the assets
 - as a developer I would like to have access to the data with examples of usage (i.e. integration into a GIS or web application)

3. **Review status of IP release**: To be discussed.

4. **Formats**:
  - CSV
  - GeoJSON with indicators generated from PostGIS
  - GeoPackage with indicators generated from PostGIS
    - look into including the styling (Should Have)


# References:

- https://www.preventionweb.net/english/professional/networks/private/draft/
- JRC data download site: https://ghsl.jrc.ec.europa.eu/download.php
