## SDG National Reporting Initiative Website

1. Clone the [`sdg-nri-website`](https://github.com/OpenDataEnterprise/sdg-nri-website) repository.
1. In a command-line terminal, navigate to the repository's root directory and use [Bundler](https://bundler.io/) to install the Ruby dependencies by running `bundle install`.
1. Once Bundler is finished installing dependencies, you can run a local web server simply by running `bundle exec jekyll serve --config _config.yml,_config-development.yml`. The `--config` flag allows you to specify a comma-separated list of configuration YAML files to use with the application. In this case, `_config.yml` is the default configuration, and `config-development.yml` holds environment-specific configurations (e.g. the root URL of the API to use).

## SDG National Reporting Initiative API

1. Clone the [`sdg-nri-api`](https://github.com/OpenDataEnterprise/sdg-nri-api.git) repository.
1. In a command-line terminal, navigate to the repository's root directory and use npm or Yarn to install the Node.js dependencies by running `npm install` or `yarn install`.
1. In the repository's root directory, there should be a file named `.env.example`. Copy this file into a file named `.env` in the same directory, and fill out the environment variable values. The most relevant values for development are those that configure the PostgreSQL connection.
1. Once the dependencies are finished installing and you have configured the application, you can start a local API server by running `node ./bin/www`.