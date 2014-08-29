There are two formats currently supported for configuration files: JSON and XML (deprecated, will be removed in 3.0).

The JSON configuration is designed so that you can take your current require.js configuration object (if you already have one) and use it without having to modify it. Some advanced options will not be available this way.

The ```RequireJsNet.Examples``` project contains two example configurations ([basic](https://github.com/vtfuture/RequireJSDotNet/blob/master/RequireJsNet.Examples/RequireJS.json) and [complex](https://github.com/vtfuture/RequireJSDotNet/blob/master/RequireJsNet.Examples/RequireJS.complex.json)).

A description of the available configuration options and what their effects are is provided below:

* ```paths```: Compatible with requirejs.js' [paths object](http://requirejs.org/docs/api.html#config-paths). The only difference is that you have the posibility of specifying a [default bundle](https://github.com/vtfuture/RequireJSDotNet/wiki/Compressor:-concepts) at a path level.

* ```shim```: Compatible with require.js' [shim object](http://requirejs.org/docs/api.html#config-shim). The only difference is that the ```init``` property that you can define when configuring require.js via javascript is not supported.

* ```map```: Compatible with require.js' [map object](http://requirejs.org/docs/api.html#config-map).

* ```bundles```: Compatible with require.js' bundles object, though many of the features are not available.

The example below illustrates the possibilities that will work with the parser:
```
      "bundles": {
          "jqplot": [ "jquery", "jqplot" ], // all the items will have the "standard" compression level,
                                            // virtual will be false
                                            // the outputPath is computed using the bundle's id
          "jqueryBundle": {
              "virtual": "true",
              "items": [ "jquery" ]
           },
          "jqvalUnobtrusive": ["jquery-validate-unobtrusive", "jquery-validate"],
           "full": {
           "outputPath": "Bundles\\full.min.js",
              "items": [
                  {
                      "path": "bootstrap",
                      "compression": "none"
                  },
                  {
                      "path": "amplify",
                      "compression": "standard"
                  }
              ],
               "includes": ["jqueryBundle", "jqvalUnobtrusive", "jqValidate"]
          }
        }
```

For a better understanding of the various compressor options, see the [compressor documentation](https://github.com/vtfuture/RequireJSDotNet/wiki/Compressor:-concepts).

* ```autoBundles```: used for defining autoBundles. Example:

```
       "autoBundles": {
         "full": {
            "outputPath": "bundles\\auto\\",  // note the trailing slash, 
                                              // otherwise it will be considered a 
                                              // filename and outputted as such
            "include": [
                {
                    "directory": "\\controllers\\Root\\"
                },
                {
                    "file": "jquery"
                }
            ]
       }

```

For a better understanding of the various autoCompressor options, see the [autoCompressor documentation](https://github.com/vtfuture/RequireJSDotNet/wiki/Compressor:-basics) .