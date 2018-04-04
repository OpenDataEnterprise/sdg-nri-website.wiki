# File and Directory Organization

All directory paths given relative to the root directory of the project repository.

## Static Assets

All of the typical static assets such as images, as well as the final-built JavaScript and CSS files, should be located under the `assets` directory.

### Markup (HTML)

There are only a couple of layout templates in use. Most of the content will either be in the `_page` or `_include` files. If there is content on a page that is being included, the [Liquid](https://shopify.github.io/liquid/) `include` statement (e.g. `{% include some_content.html %}`) should tell you which file (under the `_include` directory) contains that content.

* Page templates should be located under `_layouts`.
* Page includes should be located under `_includes`.
* Pages should be located under `_pages`.

### Styling (CSS)

* All of the site styles should be located under `_app/sass`.
* Compiled CSS should be located under `assets/css`.

### Scripts (JavaScript)

* All of the general scripts should be located under `_app/scripts`.
* Vue single file components should be located under `_app/vue`.
* Compiled JavaScript should be located under `assets/js`.

### Graphics and Icons

Almost all of the icons used in the website were built into a custom icon font using the [Icomoon](https://icomoon.io/) app. 

* Graphical assets ready for deployment should be under the `assets/img` directory.

### Featured images for resources

These are hosted in the configured Amazon S3 bucket.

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