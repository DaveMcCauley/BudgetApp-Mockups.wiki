## Compilation Strategy
Javascript for our mockups fall into two basic categories. Core code that will be used not only in our mockups but also in our finnal application. Page-specific code exists only to make the mockups appear functional, or provides state changes to demonstrate things.

Since this is a mockup application... we need the ability to quickly add javascript files on the fly. It really doesn't deserve the complexity of a full-blown module loading solution like RequireJS or Browserify. 

> The strategy favors simplicity and speed over complexity.

## Folder Structure
For compilation the the folder structure defines the final javascript files created. The folder structure is constructed as follows: 
  
    |-- /dev
        |-- /assets
            |-- /js
                |-- /core-post
                |-- /core-pre
                |-- /<foo>  
                |-- /<bar>  
                |   |--<subfolder> 
                |   |--<another subfolder>
                | 
                |-- /<...etc  >
                |-- /vendor
                    |--/<library>
                    |--/<another library>

The `grunt concat:js` task compiles javascript files from each subfolder below `/dev/assets/js` in to a single file with same name as the subfolder. For example... in the above directory tree the following files would be compiled:
* core-post.js
* core-pre.js
* foo.js
* bar.js
* ...etc.js

> Files in `/dev/js/assets/vendor` and below are never compiled by the grunt tasks. Use this directory for storing third-party libraries that are not managed by NPM, Bower, etc. Rather than copy from the managed locations, simply add managed dependency files their folder location using a `config.inc` file as described below to include them in your application.

## Selecting Files for Compliation
### Using a config.inc file
In each subfolder below `/dev/assets/js` you can include a file named `config.inc` to include any files you want to include in the compiled file. The file contains any valid [grunt compact format](http://gruntjs.com/configuring-tasks#compact-format) for src. Do not include the brackets. Files may be added in any order you require. Wildcards and [globbing patterns](http://gruntjs.com/configuring-tasks#globbing-patterns) can be used.

For example if you wanted to build a file called `mypage.js` that included the following:
* `foo-library.js` file stored in `/dev/assets/js/vendor/foo/` 
* all of the .js files stored in `/dev/assets/js/vendor/bar/`
* and all .js files in the `/dev/assets/js/mypage` folder
* and all of the .js files in subfolders below `/dev/assets/js/mypage`

You'd first create the folder `/dev/assets/js/mypage`. Then create the file `config.inc` in the `/dev/assets/js/mypage` folder. The 'config.inc' file would contain the following: 

    dev/assets/js/vendor/foo/foo-library.js,
    dev/assets/js/vendor/bar/*.js,
    dev/assets/js/mypage/**/*.js

The files will be concatenated in the order listed in the file.

###Default file selection
If the `grunt concat:js` task does not find a `config.inc` file in the `/dev/assets/js/bar` folder, it will compile every file in `/dev/assets/js/bar` folder along with every subfolder below it into `bar.js` file. When using this method grunt will pick files and subfolders recursively. The globbing pattern sorts the file/folders, but you should not depend on sorting to control compilation order.
> If the compilation order is critical for your dependency tree, use a `config.inc` file. You can always select the files you need first, and use wildcards for the remainder of the files. 