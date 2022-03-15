## Initial status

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
    2. Update template `pom.xml`
    3. Update changelog <sup>3<sup>
    4. commit all these changes and the stable branch.
4. **Release** 
    2. Trigger mapstore releaser
    3. Release `mapstore-services` and other modules on maven repo 
    4. Download the artifacts (binary, war, printing-module) and upload them in the release. 
    5. Upload artifacts to a **new** draft release, pointing to the latest commit of the branch (with fixed versions) 
    6. publish the release (this creates a new tag)
    7. Create read the docs for the release tag
    8. Publish **MapStoreExtension** release (it has it's own steps). 
5. **Post release**
    1. Reset versions to SNAPSHOT, increase package.json to next minor.
    2. on master branch:
          1. Commit changelog <sup>3<sup>
          2. Update release procedure if needed
6. **Public relations**
    1. Blog post
    2. mailing list
7. **Close**
    1. Close the issue 
    2. Close the milestone (or ZenHub release)


*notes*
<sup>1<sup> Only for major release. 
<sup>2<sup> This can be done by the mapstore-releaser (snapshot build for the current stable should also be deployed in CI/CD). 
<sup>3<sup> The changelog have to be changed to work on new releases for github (actually they are based on milestones).

## Analysis

Points **1** and **2** have to be manual. Point 1 because the dependencies versions have to be set to fixed accordigly with our updates to the various libraries. At least until geostore and proxy are outside the application. Point 2 bacause we have manual tests.

**Point 3.1**  could be automated (it is the execution of one command `mvn versions:set -DnewVersion=<VERSION> -DprocessAllModules -DgenerateBackupPoms=false`. **3.2** and **3.3** maybe automated but we have to investigate. We may not need to update the template if we adopt the new project system. 

**Point 4** is already mostly automatic. Publishing of the packages and creation of the release can be automated. Anyway is not that work. Moreover we want to manually edit the github release, so this is not needed. 

**Point 5** have to be done manually in any case. 

**Point 6 and 7** are human driven. 

## Suggestions

We could remove the changelog in order to simplify a little more. We could improve our CI/CD to deploy dependencies and maven packages that are missing to simplify the amount of manual work and avoid mistakes. 

## Conclusions

The procedure will be simplified a lot by #7165. Other improvements can come from only from the usage of new project system. (also migration guidelines, after a first difficulty of migrating to new project system, should benefit of the new work). 

