The SDG National Reporting Initiative website makes minimal use of Sass frameworks, using only [Bourbon Neat](https://neat.bourbon.io/) to provide grid layouts.

The project-specific styles should be written in [partial Sass files](https://sass-lang.com/guide) located under `_app/sass/sdg`. Although the styling rules are not perfectly distributed, the naming of the partial files are meant to serve as a hint as to the relevant application of the styles contained.

`_app/sass/sdg.scss` is a centralized import file meant to simplify compilation. All partials that you wish to use in the website should be imported into `sdg.scss`.

During the build process, [webpack](https://webpack.js.org/) will process the `sdg.scss` file and output a finished CSS file under `assets/css`. See `webpack.sass.js` under the website root directory for configuration details.