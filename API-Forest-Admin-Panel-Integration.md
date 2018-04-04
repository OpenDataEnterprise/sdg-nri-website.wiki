An API microservice was generated for the project by [Forest Lumber](https://www.forestadmin.com/lumber/) to allow Forest to communicate with the project database. The [SDG National Reporting Initiative API](https://github.com/OpenDataEnterprise/sdg-nri-api) was extended from this microservice.

Since the generated API utilizes [Sequelize](http://docs.sequelizejs.com/) as an ORM (object-relational mapping) framework, the internal API also makes use of Sequelize out of convenience.

Middleware for Forest API endpoints should be located under `routes/forest`.