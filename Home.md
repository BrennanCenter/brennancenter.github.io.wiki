Welcome to the knowledge base for development of the Judicial Processes visualization for the Brennan Center for Justice.

# Overview
The visualization is composed of 4 modules:
  * Corpus (the dropdown boxes)
  * Atlas (the map)
  * Abacus (the legend/bar chart)
  * Oculus (the details display)

Each module is represented by its own javascript file in the [js/dev](https://github.com/BrennanCenter/brennancenter.github.io/tree/master/js/dev) directory (along with other supporting js files).

## Public Release
**Note: To deploy for public release, all the files are concatenated together and then _minified_**
Minification is a process of reducing the file size so that the file downloaded by the end-user is much smaller than the files put together.

The file deployed for public release is cats.min.js

## Development

Development requires a few tools:
   * Jekyll
     * To assemble the website
   * npm
     * To install the javascript libraries
   * bootstrap
     * To lay out the visualization's web page and make it mobile-friendly

### Initial Checkout
When you first clone the repository to do work on the javascript files, you'll need to make sure ruby and npm (comes with nodejs) are installed and run:

`bundle install`

`npm install`

These commands will install all the libraries required to work with github-pages and the visualization itself.
There are custom npm commands (defined in [package.json](https://github.com/BrennanCenter/brennancenter.github.io/blob/master/package.json#L19)):

The most useful one generates a new cat.min.js file from the [development files](https://github.com/BrennanCenter/brennancenter.github.io/wiki#files).

`npm run minify`

Whenever you wish to test a change you'll need to run that command to see the effects in your browser.  The new cats.min.js you generate must then be committed into the repository to make your changes public.

### Files
  * [schematica.js](https://github.com/BrennanCenter/brennancenter.github.io/blob/master/js/dev/schematica.js)
    * This brings all the modules together and serves as the main entry point.
  * [corpus.js](https://github.com/BrennanCenter/brennancenter.github.io/blob/master/js/dev/corpus.js)
    * Reads & parses the dataset, and lays out the buttons and dropdowns
  * [atlas.js](https://github.com/BrennanCenter/brennancenter.github.io/blob/master/js/dev/atlas.js)
     * Renders & updates the map display (also
  * [abacus.js](https://github.com/BrennanCenter/brennancenter.github.io/blob/master/js/dev/abacus.js)
     * Renders & updates the barchart/legend display
  * [oculus.js](https://github.com/BrennanCenter/brennancenter.github.io/blob/master/js/dev/oculus.js)
     * Renders the detail paragraphs and tables
  * [tellus.js](https://github.com/BrennanCenter/brennancenter.github.io/blob/master/js/dev/tellus.js)
     * Custom tooltips implementation designed to work with SVG and HTML elements
  * [askus.js](https://github.com/BrennanCenter/brennancenter.github.io/blob/master/js/dev/askus.js)
     * Renders the button/dropdown widgets (used by corpus)

If you see a cat.js file, you can safely ignore it or delete it (git won't see it).  It is simply the result of concatenating all the individual development files.  You can also run:

`npm run clean`
