* Forest is meant to provide an interface for managing data within the project database.
* Forest does not provide any methods of directly editing page content for the website.
* The technologies underlying Forest do not fully support the features used by the project in the PostgreSQL database, and as such, Forest can sometimes run into issues with fetching data from certain tables in certain contexts.

    For example, because the Sequelize models that the API relies upon do not support the `UUID` data type, the models have been defined using the least restricting and most semantically viable supported type, `TEXT`. When using a search widget on tables that use UUID fields, the search fails due to invalid processing it attempts on the `UUID` fields that will generate an error.
* Unfortunately, the list of field editing widgets can be somewhat limited and cannot be customized, so the method of interacting with certain fields may not be ideal.