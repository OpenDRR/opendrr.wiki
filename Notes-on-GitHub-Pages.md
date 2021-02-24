Notes on GitHub Pages related to the OpenDRR Project

_(early draft, work-in-progress)_

## Structure under https://opendrr.github.io/

> There are three types of GitHub Pages sites: project, user, and organization. (_from [GitHub Docs](https://docs.github.com/en/github/working-with-github-pages/about-github-pages#types-of-github-pages-sites)_)

* `/` (organization site: https://github.com/OpenDRR/opendrr.github.io)
* `/data` (project site: https://github.com/OpenDRR/data)
* `/documentation` (project site: https://github.com/OpenDRR/documentation)

There is a possibility of namespace clashing:

* https://www.freecodecamp.org/news/publishing-an-organization-homepage-on-github-pages-347dbd700f4e/
* https://stackoverflow.com/questions/25396383/does-a-folder-in-my-user-site-conflict-with-a-project-site

but fortunately, as long as we are careful, all these sites can co-exist together nicely, giving the end users a unified experience.

## Design

* [Figma](https://www.figma.com/file/SbE720UFD1mpXf2Wxrso0W/Untitled?node-id=0%3A1) (See [[Data Dissemination Strategy]])

## Themes / templates

### 1. canada-ca/canada-ca-jekyll-boilerplate

Pulls in [wet-boew/gcweb-jekyll](https://github.com/wet-boew/gcweb-jekyll) as a remote theme.

Based on GCWeb [FIXME]
* [Working examples - Canada.ca](https://ssl-templates.services.gc.ca/app/cls/wet/gcweb/v4_0_18/demos/index-en.html?wbdisable=true)

Confused?  See [What is the difference with the wet-boew/gcweb-jekyll variant? · Issue #1 · canada-ca/canada-ca-jekyll-boilerplate](https://github.com/canada-ca/canada-ca-jekyll-boilerplate/issues/1)

Demo: https://wet-boew.github.io/gcweb-jekyll/

### 2. jekyll-info-viz

This is being used because of the added [Leaflet](https://leafletjs.com/) integration to display mobile-friendly interactive maps.

This was (sort of) forked from [wet-boew/gcweb-jekyll@e0551ba](https://github.com/wet-boew/gcweb-jekyll/commit/e0551bae3d9e5ef79ca89a35b83b99c7c14069cb) which is extended to create https://opendrr.github.io/data, for example.

## Convert research papers from AsciiDoc format to HTML GitHub Pages

https://github.com/OpenDRR/documentation/blob/master/docs/opendrr-platform.adoc

The jekyll-asciidoc to the rescue!  It works pretty well!  Unfortunately, it is not one of GitHub's whitelisted plugin, see https://pages.github.com/versions/

Potential solutions:
* https://github.com/marketplace/actions/jekyll-actions (Docker)
* https://github.com/limjh16/jekyll-action-ts (JavaScript)

Some potential solutions:
* [asciidoctor-ghpages-action/asciidoctor-ghpages.yml at main · manoelcampos/asciidoctor-ghpages-action](https://github.com/manoelcampos/asciidoctor-ghpages-action/blob/main/.github/workflows/asciidoctor-ghpages.yml)
* https://go-team.pages.debian.net/, https://salsa.debian.org/go-team/go-team.pages.debian.net (Makefile calling asciidoctor)

## Other sample GC websites

* https://digital.canada.ca/, source: https://github.com/cds-snc/digital-canada-ca ([comment by Joost](https://github.com/OpenDRR/riskprofiler/issues/3#issuecomment-589474585))
* https://eccc-msc.github.io/open-data/readme_en/, source: https://github.com/ECCC-MSC/open-data ([comment by Joost](https://github.com/OpenDRR/documentation/issues/2#issuecomment-576765613))

## Quick references

Jekyll:

* [Quickstart | Jekyll • Simple, blog-aware, static sites](https://jekyllrb.com/docs/)
* [Directory Structure | Jekyll • Simple, blog-aware, static sites](https://jekyllrb.com/docs/structure/)
* [Layouts | Jekyll • Simple, blog-aware, static sites](https://jekyllrb.com/docs/layouts/)
* [Testing your GitHub Pages site locally with Jekyll - GitHub Docs](https://docs.github.com/en/github/working-with-github-pages/testing-your-github-pages-site-locally-with-jekyll)

## Future explorations

* Netlify CMS
    * [Netlify CMS requirements · Issue #7 · canada-ca/canada-ca-jekyll-boilerplate](https://github.com/canada-ca/canada-ca-jekyll-boilerplate/issues/7)
    * [Working with Netlify CMS and GitHub Pages – SB-PH](https://sb-ph.com/posts/2019/01/working-with-netlify-cms-and-github-pages/)
    * https://www.reddit.com/r/webdev/comments/8r9rdl/user_auth_with_netlify_without_identity/
    * https://github.com/vencax/netlify-cms-github-oauth-provider
    * https://cnly.github.io/2018/04/14/just-3-steps-adding-netlify-cms-to-existing-github-pages-site-within-10-minutes.html
* [Quire (Getty Publications) | Getty Publications | The Getty](https://www.getty.edu/publications/digital/platforms-tools.html) (looks very pretty, but more for arts-related electronic publications?)
    * https://github.com/thegetty/quire
    * Tutorial and documentation: https://quire.netlify.app/
* Hugo:
    * [Host on GitHub | Hugo](https://gohugo.io/hosting-and-deployment/hosting-on-github/)
    * [Hugo setup · Actions · GitHub Marketplace](https://github.com/marketplace/actions/hugo-setup#%EF%B8%8F-workflow-for-asciidoctor)
    * [wowchemy/starter-research-group: 👥 Create a stunning Research Group Website with Wowchemy and Hugo](https://github.com/wowchemy/starter-research-group)
    * [Wowchemy Research Group](https://research-group.netlify.app/)
    * [Write from your sofa with the built-in CMS | Wowchemy: Free Website Builder for Hugo](https://wowchemy.com/docs/getting-started/cms/)
    * [Create a site with Github/Gitlab | Wowchemy: Free Website Builder for Hugo](https://wowchemy.com/docs/getting-started/install/)
