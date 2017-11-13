* DONE: change partial names to always include folder name 
* DONE: global data object for all json files 
* DONE: check why useref task is not always working
    * appears to be an problem with line endings (https://github.com/jonkemp/gulp-useref/issues/124)

* ==> maybe add a check to see if useref worked properly or force correct line endings (?)

* DONE: global data object for all json datas
* DONE: check that all gulp.src() use `return` see https://github.com/gulpjs/gulp/blob/master/docs/recipes/running-tasks-in-series.md
* DONE: redefine folder structure 
    * /pages
    * /components
    * /scaffolding
    * /layouts
* DONE: update watch tasks to match new folder structure
* DONE: Think about using frontmatter to extract YAML/JSON from pages header for meta information
    
* PREPARED: create custom partial helper {{include partialname multipleVariables}} !! needs to have the same context, variables, and functionality as using {{> partialName }}
    * enable arrays and objects to be passed

* clean up tasks with /lib folder and imports

* fix performance issue in handlebars task -> create hb stream partials only once or on changes

* image tasks, font tasks, ...? need to be distributed for each component (analog to js and css)

* change dependencies between /resources and /component folders, or at least change configuration of multiple resource folders

* move icons to svg folder, adjust icon creation task -- TO DISCUSS: icons vs. svg - should not be in same folder because of font creation ==> add svg folder and copy tasks for /icons and /svg

* move configuration to js folder, remove _mock folder -- TO DISCUSS: practicality for backend when copying resources