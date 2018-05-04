## Introduction

[Sass](https://sass-lang.com/) is a CSS preprocessor that helps make CSS easier to write, providing convenient syntax and features that are not available with plain CSS. Sass accomplishes this is by taking files in Sass/SCSS syntax and compiling them into working CSS files.

Although [webpack](https://webpack.js.org/) is written to be a JavaScript module bundler, it is also used in this project to compile Sass files.

## How it's Used

The SDG National Reporting Initiative website makes minimal use of Sass frameworks, using only [Bourbon Neat](https://neat.bourbon.io/) to provide grid layouts.

Project-specific styles are written in SCSS syntax and split into multiple smaller [partial Sass files](https://sass-lang.com/guide) (to ease maintenance) located under `_app/sass/sdg/`.

`_app/sass/sdg.scss` is the centralized import file for all styles specifically written for the website, and all partials that you wish to have available in the website should be imported into `_app/sass/sdg.scss`. During the build process, webpack processes `_app/sass/sdg.scss` and outputs a finished CSS file under `assets/css/`.

See `webpack.sass.js` under the website's root directory for configuration details.
