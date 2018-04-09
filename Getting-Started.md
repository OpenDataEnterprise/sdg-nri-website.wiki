## SDG National Reporting Initiative Website

1. Clone the [`sdg-nri-website`](https://github.com/OpenDataEnterprise/sdg-nri-website) repository.
1. In a command-line terminal, navigate to the repository's root directory and use [Bundler](https://bundler.io/) to install the Ruby dependencies by running `bundle install`.
1. Once Bundler is finished installing dependencies, you can run a local web server simply by running `bundle exec jekyll serve --config _config.yml,_config-development.yml`. The `--config` flag allows you to specify a comma-separated list of configuration YAML files to use with the application. In this case, `_config.yml` is the default configuration, and `config-development.yml` holds environment-specific configurations (e.g. the root URL of the API to use).

## SDG National Reporting Initiative API

1. Clone the [`sdg-nri-api`](https://github.com/OpenDataEnterprise/sdg-nri-api.git) repository.
1. In a command-line terminal, navigate to the repository's root directory and use npm or Yarn to install the Node.js dependencies by running `npm install` or `yarn install`.
1. In the repository's root directory, there should be a file named `.env.example`. Copy this file into a file named `.env` in the same directory, and fill out the environment variable values. The most relevant values for development are those that configure the PostgreSQL connection.
1. Once the dependencies are finished installing and you have configured the application, you can start a local API server by running `node ./bin/www`.

## PostgreSQL

There are many different ways to set up a production PostgreSQL server depending on the platforms you are using. This section will only cover setting up a local database server for development purposes on the most common platforms.

It is recommended that you use your operating system's package manager to install PostgreSQL (it should be at least version 9.6), but general-purpose installation instructions can be found on the [official PostgreSQL installation documentation](https://www.postgresql.org/docs/10/static/installation.html).

### Debian/Ubuntu Linux

Create a file `/etc/apt/sources.list.d/pgdg.list` containing the appropriate line depending upon your distribution:

* Debian Stretch 9.x: `deb http://apt.postgresql.org/pub/repos/apt/ stretch-pgdg main`
* Debian Jessie 8.x: `deb http://apt.postgresql.org/pub/repos/apt/ jessie-pgdg main`
* Debian Wheezy 7.x: `deb http://apt.postgresql.org/pub/repos/apt/ wheezy-pgdg main`
* Ubuntu 17.04: `deb http://apt.postgresql.org/pub/repos/apt/ zesty-pgdg main`
* Ubuntu 16.04: `deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main`
* Ubuntu 14.04: `deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main`

After the file has been added detailing the proper package repository, add the signing key used to authenticate packages from the newly configured repository, then update the list of known packages on your system:

```
$ wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
$ sudo apt update
```

After the list of packages has been updated, you should be able to install PostgreSQL through the APT package manager:

```
$ sudo apt install postgres-10
```

The APT installation should set up the PostgreSQL service to automatically start and stop with your system, as well as set up a basic administrative user. To test that the default setup has been properly initialized, run the following commands:

```
$ sudo su postgres
# cd
# psql
```

You should now be logged into the PostgreSQL command line client and see the following prompt:

```
postgres=#
```

If this is not the case, your installation may not have succeeded. If you 
