Regarding the use of custom domain, and including subdirectories from other repos under the same domain:

1. Use a GitHub workflow file.
2. Build main site as usual.
3. Checkout a pre-built site from other repo, e.g. the gh-pages branch of OpenDRR/documentation
4. Copy the above (w/o .git directory) into _site/documentation
5. Deploy with peaceiris/actions-gh-pages@v3 as before, with the cname setting pointing to the desired custom domain name, which ensures the file CNAME is generated for the final site.  GitHub relies on this file for custom domain name to work.  Without this, each deploy would clear the custom domain setting!

Demo at:
* https://github.com/anthonyfok/test-top-level-custom-domain (source: `main` branch; deploys to: `gh-pages` branch)
* https://opendrr.musicasacra-zh.org/  (where opendrr.musicasacra-zh.org is a temporary spare domain for testing)
* https://opendrr.musicasacra-zh.org/documentation/

GitHub Actions log:
* https://github.com/anthonyfok/test-top-level-custom-domain/runs/2807109881?check_suite_focus=true

Note: This is definitely not the only way to do it, and probably not the best way either, but it is a proof-of-concept with minimal changes to existing repos.