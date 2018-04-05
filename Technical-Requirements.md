## Development

For development on both the SDG National Reporting Initiative website and API requires the following to be available on your development machine:

* [Ruby](https://www.ruby-lang.org/en/) (it is recommended to use a version manager such as [RVM](https://rvm.io/) when installing)
* [Bundler](https://bundler.io/)
* [Node.js](https://nodejs.org/en/): 
* [Yarn](https://yarnpkg.com/en/) (optional)

You will also require a [PostgreSQL](https://www.postgresql.org/) database (at least version 9.6) to be available. This may be hosted on your development machine if you are developing locally, but should be hosted from a service provider such as Heroku or AWS if you are deploying the site onto the web.

Since the API is integrated with [Forest](https://forestadmin.com/), it is recommended that you have a Forest account.

## AWS (Amazon Web Services)

Although the project currently makes use of [AWS](https://aws.amazon.com/) for much of its production infrastructure, the services that the application truly relies upon are:

* [Amazon S3](https://aws.amazon.com/s3/): Provides asset and configuration storage.
* [Amazon SES](https://aws.amazon.com/ses/): Provides e-mail functionality to forward processed form data.