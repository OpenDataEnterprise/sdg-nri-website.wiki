## Integration with Forest Admin

An API microservice was generated for the project by [Forest Lumber](https://www.forestadmin.com/lumber/) to allow Forest to communicate with the project database. The [SDG National Reporting Initiative API](https://github.com/OpenDataEnterprise/sdg-nri-api) was extended from this microservice.

Middleware for Forest API endpoints should be located under `routes/forest/`.

### Sequelize ORM

Since the generated API utilizes [Sequelize](http://docs.sequelizejs.com/) as an ORM (object-relational mapping) framework, the internal API also makes use of Sequelize out of convenience. With Sequelize, you define intermediate data models that allow you to interact with your database in a more abstracted and convenient manner.

The models should be located under the `models/` directory. These models should largely mirror the existing database schema.

## Internal API

The internal API endpoints are defined under `routes/api/v1/`.

[`express-validator`](https://github.com/ctavan/express-validator) is used to provide parameter validation.