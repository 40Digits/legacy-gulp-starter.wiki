# Scripts

As with previous setups, you'll notice that we are utilizing Browserify. The general setup is the same, and hasn't changed much. 

## Bundling
What's Bundling? Well in a sense it's exactly what the word stands for. We are bundling a set of scripts together and forming a new one. 

Traditionally we've always needed one .js file. Most of the time, it went by main.js or app.js. This however was limiting in a sense that we couldn't generate separate js files. For example we can now have a separate bundle that is specifically tailored for Internet Explore 8.

## Settings

At the moment there is only one bundle setup in `_gulp/config.js` under browserify.
```js
bundleConfigs: [{
  entries: [],
  dest: _assets.scripts,
  outputName: 'main.js',
  sourceJS: _source.scripts + 'main.js',
  configJS: _source.scripts + 'config/configMain.js'
}]
```

Two bundles:
```js
bundleConfigs: [{
  entries: [],
  dest: _assets.scripts,
  outputName: 'bundleOne.js',
  sourceJS: _source.scripts + 'bundleOne.js',
  configJS: _source.scripts + 'config/configBundleOne.js'
},{
  entries: [],
  dest: _assets.scripts,
  outputName: 'bundleTwo.js',
  sourceJS: _source.scripts + 'bundleTwo.js',
  configJS: _source.scripts + 'config/configBundleTwo.js'
}],
```

* sourceJS - defines your source file name. Needs to be placed in `_src/js/` directory.
* configJS - config file which pulls in exports. Needs to be placed in `_src/js/config/`.

## Best Practices
* JS that is used only on one part of your project, for example you have a slider or accordion. These should to be placed under `_src/js/modules/`
* JS that encompasses a template or whole page should to be placed under `_src/js/views/`
* Plugins & extensions should to be prefixed with `jquery.` and placed under `_src/js/plugins/`

