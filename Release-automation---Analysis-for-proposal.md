Given that the [#7165](https://github.com/geosolutions-it/MapStore2/issues/7165) has been done, this document what to analyze the current release procedure in order to identify the points that can be automated.

The release is made of 7 phases.

1. **Initialization**
     1. create the Issue
     2. create the branch <sup>1</sup>
     3. **on master branch** Increase versions (`package.json` verson , `pom.xml` snapshot for `mapstore-services` and other) <sup>1</sup>
     4. **On release branch** Fix dependencies to **not** use `-SNAPSHOT` (`geostore`, `http-proxy`, `mapfish-print`, ...)<sup>1</sup>
     5. Create read the docs for the release branch <sup>1</sup>
2. **Testing / Backports / Fixes**
3. **Release Preparation**
    1. Fix versions for `mapstore-services` and other modules (`pom.xml`)
    2. Update template poms
    3. Update changelog
4. **Release** 
    2. Trigger mapstore releaser
    3. Release `mapstore-services` and other modules on maven repo <sup>2<sup>
    4. Download the artifacts (binary, war, printing-module) and upload them in the release. 
    5. Upload artifacts to a **new** draft release, pointing to the latest commit of the branch (with fixed versions) 
    6. publish the release (this creates a new tag)
    7. Create read the docs for the release tag
5. **Post release**
    1. Reset versions to SNAPSHOT, increase package.json to next minor.
    2. on master branch:
          1. Commit changelog 
          2. Update release procedure if needed
6. Public releations
    1. Blog post
    2. mailing list
7. Close
    1. Close the issue and the milestone (or zenhub release)