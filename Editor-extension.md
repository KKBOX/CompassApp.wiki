Compass.app v1.11 adds experimental autocomplete support for editors, so you can code even faster. 

There is only Vim plugin right now, Contributions are veery welcome.

## Vim

* Install https://github.com/handlino/CompassApp/tree/master/editor_extensions/vim-compassapp
* Use Compass.app to watch a project
* Open a SCSS file, and type `@import "compass/css3";`.
* Once you save it, Compass.app will build autocomplete files. You can also use "Clean & Compile" to force Compass.app build them:

![Clean & Compile](http://dl.dropbox.com/u/132028/compass-app/screenshots/clean_compile_option.png)

* You can use Ctrl-x/Ctrl-o to trigger Vim omni complete for Sass mixins. If you type `$` first, you can complete Sass variables.

![Vim OmniComplete](http://dl.dropbox.com/u/132028/compass-app/screenshots/vim-omni-complete.png)
![Vim OmniComplete: Variables](http://dl.dropbox.com/u/132028/compass-app/screenshots/vim-omni-complete-variables.png)
