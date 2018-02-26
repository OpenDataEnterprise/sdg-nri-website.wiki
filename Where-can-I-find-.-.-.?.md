### Static Assets

All of the typical static assets such as images, as well as the final-built JavaScript and CSS files, should be located under the `assets` directory.

#### Icons

Almost all of the icons used were built into a custom icon font using the [Icomoon](https://icomoon.io/) app. The original assets should be under the `assets/img` directory.

#### Featured images for resources

These are hosted in the configured Amazon S3 bucket.

### JavaScript

All of the JavaScript for the site is under the `_app` directory.

### Styling

All of the styling of the website is implemented via SCSS files that are compiled by Sass into a combined CSS file. The styles are broken up into different directories and files to make them more manageable.

Check the `_sass` directory to access the styles. The `sdg.scss` file directly under the `_sass` directory is where the list of files to be used for the final stylesheet is defined.

### Markup

There are only a couple of layout templates in use. Most of the content will either be in the `_page` or `_include` files. If there is content on a page that is being included, the _Liquid_ include statement (e.g. `{% include some_content.html %}`) should tell you which file (under the `_include` directory) contains that content.