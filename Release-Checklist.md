* Create a branch (**0.N.x**)  
* Create a CDN folder for the theme ( [http://cdn.mapstore2.geo-solutions.it/**0.N**/](http://cdn.mapstore2.geo-solutions.it/0.N/) )  
* Commit on the new branch to change from rawgit to our CDN (index.html)   
* Change [QA Jenkins job](http://build.geo-solutions.it/jenkins/view/MapStore2/job/MapStore2-QA-Build/) to build the new branch, enable the job continuous deploy  
* Test on QA [http://qa.mapstore2.geo-solutions.it/mapstore/](http://qa.mapstore2.geo-solutions.it/mapstore/)  
    * Any fix must be done on both **0.N.x** and **master** branch  
    * Test **everything**, not only the new features  
* Create a [github release](https://github.com/geosolutions-it/MapStore2/releases) pointing to the branch **0.N.x**  
* Get the [latest mapstore.war](http://build.geo-solutions.it/jenkins/job/MapStore2-QA-Build/ws/web/target/mapstore.war) from the QA Jenkins build and upload it to github  
    ( from the job configuration page there is a link to access the job workspace to easily download the built WAR )
* Write release notes with links to closed issues 
* EITHER launch Jenkins job [MapStore2-Releaser](http://build.geo-solutions.it/jenkins/job/MapStore2-Releaser/) OR upload the war to stable  
* Close the related milestone 
* Create a blog post
