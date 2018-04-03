# File and Directory Organization

All directory paths given relative to the root directory of the project repository.

## HTML

* Page templates should be located under `_layouts`.
* Page includes should be located under `_includes`.
* Pages should be located under `_pages`.

## Sass

* All of the site styles should be located under `_app/sass`.

## JavaScript

* All of the general scripts should be located under `_app/scripts`.
* Vue single file components should be located under `_app/vue`.

## Data Files

Currently, [data files](https://jekyllrb.com/docs/datafiles/) are used to populate topic lists and the country selection dropdown lists in the site.

* Data files should be located under `_data`.

## Configurations

* Jekyll configuration YAML files should reside under the root directory and begin with `_config`.
* JavaScript configurations should reside under `_app/config`.
* The [npm](https://www.npmjs.com/) scripts and packages used to prepare the site assets should be specified in `package.json` under the root directory.
* The [Webpack](https://webpack.js.org/) configurations for preparing scripts should be under the root directory as `webpack.config.js`.
* The Webpack configurations for preparing styles should be under the root directory as `webpack.sass.js`.
* The use of [Autoprefixer](https://github.com/postcss/autoprefixer) is configured in the [PostCSS](https://github.com/postcss/postcss) configuration file `postcss.config.js` under the root directory.