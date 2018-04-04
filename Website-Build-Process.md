The build process for the SDG National Reporting Initiative can be broken down into multiple steps. The broadest steps consist of:

1. Processing assets via a combination of [npm scripts](https://docs.npmjs.com/misc/scripts) and [Webpack](https://webpack.js.org/).
2. Building pages via [Jekyll](https://jekyllrb.com/).

## npm scripts

All of the npm scripts are defined in `package.json` under the project root directory. A number of them are environment-specific and are configured to execute commands in a chained manner, including invoking a Jekyll build. You can use either npm or [Yarn](https://yarnpkg.com/en/) to run the npm scripts.

### Environments

The current npm scripts support builds for three different environments:

* `development`
* `staging`
* `production`

### Pre and Post Hooks

One mechanism to understand about npm scripts is the convention of pre and post hooks. From the official npm script documentation:

> Pre and post commands with matching names will be run for those as well (e.g. `premyscript`, `myscript`, `postmyscript`).

As an example, to kick off a production build, you can use the command `yarn run build:production`. This first runs the `prebuild:production` script, then the `build:production` script.

## Processing Images

Images in `_app/images` will be processed through the `compress-images.js` script before being output into the `assets/img` directory.

Resulting build artifacts should output to `assets/img`.

## Webpack

### Styles

`webpack.sass.js` contains the webpack configuration to process all of the styles in `_app/sass`. The current process:

1. Compiles the SCSS files into CSS.
2. Runs the compiled CSS through [Autoprefixer](https://github.com/postcss/autoprefixer).
3. Minifies the resulting CSS.

Resulting build artifacts should output to `assets/css`.

### Scripts

`webpack.config.js` contains the webpack configuration to process all of the scripts in `_app/scripts`. The current process:

1. Compiles the scripts and Vue components, resolving any dependencies.
2. Minifies the resulting scripts.

Resulting build artifacts should output to `assets/js`.

## Jekyll

Jekyll will take all page files and resolve any templates or includes to generate finished pages under the `_site` directory.

Any directory not beginning with an underscore `_` will be unprocessed by Jenkins and moved directly to the `_site` directory, along with its contents, such as `assets`.

## Configuration Files

Configurations to be used with webpack in compiling the JavaScript should be in `_app/config` (e.g. `_app/config/development.js`).

Configurations to be used with Jekyll in building pages should be placed in the project root directory and begin with `_config` (e.g. `config-development.yml`).