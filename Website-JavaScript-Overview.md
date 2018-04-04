## Scripts

Because not a lot of JavaScript functionality is directly copied between the different pages of the website, each page that makes use of JavaScript has a script specifically compiled for it. These scripts are named after the pages they should be included with, such as:

* `resources.js`
* `topic.js`
* `news.js`

The `utility.js` script is meant to provide a centralized location for general functionality.

The JavaScript must be compiled through webpack to make it usable for deployment. See `webpack.config.js` for configuration details of which files are processed into which output scripts.

## Vue Components

The SDG National Reporting Initiative website uses [single file Vue.js components](https://vuejs.org/v2/guide/single-file-components.html), which define [Vue components](https://vuejs.org/v2/guide/components.html) with styling, markup, and scripting all in one self-contained file. These files should be located under `_app/vue`. The website project itself uses these files for component markup and scripting, but styling remains centralized under `_app/sass`.

The single file components must be compiled into actual JavaScript, which is handled by [vue-loader](https://vue-loader.vuejs.org/en/) for [webpack](https://webpack.js.org/).

## Vuex Global Storage

[Vuex](https://vuex.vuejs.org/en/intro.html) is used to provide centralized shared storage between Vue components. For this project, Vuex is primarily used for sharing resource filter state. You can find the [Vuex storage module] for this (https://vuex.vuejs.org/en/modules.html) defined in `_app/scripts/global-storage.js`.