This is a summary of the tasks I worked on [Sprint 28](https://github.com/OpenDRR/opendrr-platform/wiki/Sprint-28) to [Sprint 36](https://github.com/OpenDRR/opendrr-platform/wiki/Sprint-36):

## Pipeline Optimization

* [[Meta-issue] Optimize pipeline (python/add_data.sh etc.) · Issue #76 · OpenDRR/opendrr-api](https://github.com/OpenDRR/opendrr-api/issues/76)
* [Fetching file from GitHub · OpenDRR/opendrr-api Wiki](https://github.com/OpenDRR/opendrr-api/wiki/Fetching-file-from-GitHub)

## GitHub Actions

* [GitHub Actions · OpenDRR/opendrr-platform Wiki](https://github.com/OpenDRR/opendrr-platform/wiki/GitHub-Actions)

### OpenQuake as GitHub Actions

## Technical Support

* 2021-04-16 – 2021-04-19 (?): Launching a new AWS instance, mkfs.ext4 ?

* 2021-04-27: Git LFS (Zoom meeting at 1:30 p.m. Pacific)

* 2021-05-11: Converting a shallow clone to a full clone.  (It turns out that, with a shallow clone, git tracks only the very branch that was initially cloned.
    * Solution: `git remote set-branches origin '*'`, which changes .git/config as follows:
        ```diff
        -	fetch = +refs/heads/master:refs/remotes/origin/master
        +	fetch = +refs/heads/*:refs/remotes/origin/*
        ```

* 2021-05-28: `AttributeError: 'function' object has no attribute 'callfunc'` error related to the removal of `@sap.Script` `callfunc()` in OpenQuake between [3.10](https://docs.openquake.org/oq-engine/3.10/_modules/openquake/baselib/sap.html) and [3.11](https://docs.openquake.org/oq-engine/3.11/_modules/openquake/baselib/sap.html)


## Miscellaneous

* [Anthony’s random notes · OpenDRR/opendrr-platform Wiki](https://github.com/OpenDRR/opendrr-platform/wiki/Anthony%E2%80%99s-random-notes)