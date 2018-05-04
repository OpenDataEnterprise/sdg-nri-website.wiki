## Technical Skills

While the following list is not meant to be prescriptive or comprehensive, it is helpful to have developers who understand or have some experience with the following technologies:

- HTML
- Sass/SCSS
- Autoprefixer
- Jekyll
- JavaScript
- JavaScript MVC framework architecture
- JavaScript build technologies:
    - npm scripts
    - webpack
- Node.js
- Express framework
- Relational data models and relational database design
- PostgreSQL
- PL/pgSQL
- Using ORM (Object-relational mapping) libraries
- AWS (Amazon Web Services) administration
- Linux server administration
- Ansible
- Jenkins

## Software Requirements

Development on both the SDG National Reporting Initiative website and API requires the following to be available in your development environment:

- [Ruby](https://www.ruby-lang.org/en/) (using a version manager such as [RVM](https://rvm.io/) is highly recommended when installing Ruby): Required for Jekyll.
- [Bundler](https://bundler.io/): Manages Ruby dependencies.
- [Node.js](https://nodejs.org/en/): The API is implemented using technologies written for Node.js.
- [npm](https://www.npmjs.com/) (should be included in your Node.js installation): Manages Node.js dependencies and supports application build scripting.
- [Yarn](https://yarnpkg.com/en/) (optional): A more performant replacement for npm.

You will also require a [PostgreSQL](https://www.postgresql.org/) database (version 9.6 or greater) to be available. This may be hosted locally on your development machine, but should be hosted from a service provider such as Heroku or AWS if you are deploying the site onto the web.

Since the API is integrated with [Forest](https://forestadmin.com/), it is recommended that you have a Forest account.

## AWS (Amazon Web Services) Dependencies

Although the project currently makes use of [AWS](https://aws.amazon.com/) for much of its production infrastructure, the services that the application truly relies upon are:

* [Amazon S3](https://aws.amazon.com/s3/): Provides asset and configuration storage.
* [Amazon SES](https://aws.amazon.com/ses/): Provides e-mail functionality to forward processed form data.
