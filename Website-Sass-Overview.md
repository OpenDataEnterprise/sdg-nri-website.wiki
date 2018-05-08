## Introduction

[Sass](https://sass-lang.com/) is a CSS preprocessor that helps make CSS easier to write, providing convenient syntax and features that are not available with plain CSS. Sass accomplishes this is by taking files in Sass/SCSS syntax and compiling them into working CSS files.

Although [webpack](https://webpack.js.org/) is written to be a JavaScript module bundler, it is also used in this project to compile Sass files.

## How it's Used

The SDG National Reporting Initiative website makes minimal use of Sass frameworks, using only [Bourbon Neat](https://neat.bourbon.io/) to provide grid layouts.

Project-specific styles are written in SCSS syntax and split into multiple smaller [partial Sass files](https://sass-lang.com/guide) (to ease maintenance) located under `_app/sass/sdg/`.

`_app/sass/sdg.scss` is the centralized import file for all styles specifically written for the website, and all partials that you wish to have available in the website should be imported into `_app/sass/sdg.scss`.

### webpack

During the build process, webpack processes `_app/sass/sdg.scss` and outputs a finished CSS file under `assets/css/`.

See `webpack.sass.js` under the website's root directory for configuration details.

## Making Updates to the Styling

To edit the styles, you will have to update the appropriate SCSS files under `_app/sass/`. Once you have updated the files, commit your changes to the `develop` branch and push them upstream to the [website GitHub repository's](https://github.com/OpenDataEnterprise/sdg-nri-website/) `develop` branch. This triggers a staging build in Netlify which should reflect the changes on [https://staging.sdgreporting.org/](https://staging.sdgreporting.org/) when the build has completed.

**Note:** It is good practice to check your changes in your local Jekyll server (see [Getting Started](Getting-Started)) before pushing changes upstream to GitHub.

Or, if you have multiple developers working on the project, it is best to have each developer [clone the project](https://help.github.com/articles/cloning-a-repository/) and push changes to their own copies of the repository on GitHub, then submit [pull requests](https://help.github.com/articles/about-pull-requests/) when
the code is ready to be reviewed and merged into the main repository.

When the code is ready to be deployed to production, you will have to merge the `develop` branch of the [website GitHub repository](https://github.com/OpenDataEnterprise/sdg-nri-website/) into the `master` branch. Updating the `master` branch will trigger a production build.
