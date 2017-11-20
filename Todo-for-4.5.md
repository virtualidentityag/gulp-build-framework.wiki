* DONE: change partial names to always include folder name 
* DONE: global data object for all json files 
* DONE: check why useref task is not always working
    * appears to be an problem with line endings (https://github.com/jonkemp/gulp-useref/issues/124)
* DONE: add a check to see if useref worked properly or force correct line endings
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

* use same handlebars helpers for static templating and dynamic templating

* timing issue with gulp-hb and livereload (site not updated when reloading)

Timo: we can do that in 5.1 no structural change so low prio in my oppinion for 5.0

* image tasks, font tasks, ...? need to be distributed for each component (analog to js and css)

* change dependencies between /resources and /component folders, or at least change configuration of multiple resource folders

* fix performance issue in handlebars task -> create hb stream partials only once or on changes


Timo: what is the need for this task?

* move icons to svg folder, adjust icon creation task -- TO DISCUSS: icons vs. svg - should not be in same folder because of font creation ==> add svg folder and copy tasks for /icons and /svg

Timo: shouldnt we think about moving icons inside of the components folder? it is the most consequent way that icons a component needs are placed in the component folder so when you copy the component to another project the icons are included. If we do that we have to find solutions for duplicate icons which are placed and used in multiple components.

* move configuration to js folder, remove _mock folder -- TO DISCUSS: practicality for backend when copying resources

Timo: Where should _mocks be placed in the future? I see _mock is not the best place for configuration.js but js isnt a good solution too. Our "agreement" with backend vendors is: "you are not allowed to change anything in resources folders" if we have to saye "you are not allwed to change anything in resources, but configuration.js" it will weaken our "rules".

* Add /browserMatrix.json to indexr tasks' data object