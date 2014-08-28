Script concatenation and minification is realized by processing the input (related to bundles) you provide through the config and establishing what files should and should not be in a bundle. 

The actual minification is done using YUI.NET [TODO: check naming, add link].

Using the classical compressor means that  you also have to provide a manual override of all the paths included in bundles so that require.js can load  the right version

Using the autoCompressor, you only have to point it to your application's entry point(s) (easily done using a folder, generally ```~/Scripts/Controllers/```). It will detect most types of require and define calls by parsing your javascript and will then generate a tree to determine what the right scripts are for that bundle. 
In some cases, static analysis might not be enough to determine what module you're trying to load (for example, doing something like ```require(['jquery-' + lang])```), so you can control what scripts go in your bundle using the exclude/include properties of the ```autoBundle```.

The autocompressor will also generate proper require modules out of your shimmed script, whereas with the classic compressor you had to do that manually.

In order to know what files to load at runtime, the autoCompressor will automatically generate another configuration file that will be able to tell us at runtime what bundle should be loaded when. To find them, assuming your configuration file is named ```RequireJS.json```, after a build using the autoCompressor you shouds find a file named ```RequireJS.override.json```. You can also look at this file to debug possible dependency tree generation issues.

You have to keep in mind though that, if you've set the ```loadOverrides``` [TODO: check if the name is right] property to true when rendering the require config, if an overload file is present it will be loaded. If you're trying out the autoCompressor locally, you might want to set that property to false when in debug configuration, for example.

The usage of these

