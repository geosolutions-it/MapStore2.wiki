# General plan

We need different kind of documentation, for different purposes:
 * User / Installer of the MapStore2 product
 * Developer, using the MapStore2 framework / product and customizing it

We also need a place to store and organize the documentation.

GitHub Pages is a good compromise between simplicity and features.

We already have a [GitHub pages site](https://geosolutions-it.github.io/MapStore2/), but it is not mantained.

We should:
 * migrate current gh-pages site to use [Jekyll](https://help.github.com/articles/using-jekyll-as-a-static-site-generator-with-github-pages/) (so that we can write docs in markdown, instead of HTML) --> DONE
 * move gh-pages to master/docs so that we can version documentation together with the code --> TODO
 * move wiki content to master/docs and start writing docs there from now on (put a link on the wiki to the gh-pages website) --> TODO

The gh-pages HOME should contain:
 * a good introduction of MapStore2, link to download the latest standalone package and a Quick Start
 * links to the User (to be done) and Developer sections

## User docs
Should contain documentation on:
 * downloading packages
 * installing them locally
 * basic / simple configuration (e.g. pointing geostore to an external db, configuring the proxy)
 * deploying in production (war)

## Developer docs
We should concentrate on:
 * Examples
 * Tutorials / Guides
 * How-tos

We should also start to build a reference for plugins and components (at least documenting the propTypes) and then actions and reducers.

### Interactivity
Examples and tutorials should be more interactive and show code. They should also allow to play with the code.

Something like [Component Playground](https://formidable.com/open-source/component-playground/) should be implemented.