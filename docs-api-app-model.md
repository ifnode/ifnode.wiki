Model:

    app.Model(model_options: Object [, schema_options: Object])

All model`s schemas must be added by plugins

    model_options:              Options to create model. Specified by model`s schema. Recommended options:
        .name: String           Name of model
        .table: String          Name of table (for SQL databases: MySQL, PostgreSQL, etc)
        .collection: String     Name of collection (for NoSQL databases: mongodb, redis, etc)
        .columns: Object        Describe table or collection columns (example: mongoose columns)

    schema_options:             Options for build model`s schema. Specified by model`s schema.
        .db: String             Name of database (from config.db)                                          By default: first in config.db or "virtual" type
        .alias: String|Array    Aliases of model (in app.models)


Create own Schema for creating models:

    .schema                                 Name of schema
    .driver(db_config: Object)              Static method for initialize database driver. Add to Schema.fn returned driver   [optional]

    .fn                                     Alias of Schema.prototype
    .fn.initialize(model_config: Object)    Create model instance by schema                                                  [optional]
    .fn.compile()                           Return final model instance (this model can access by app.models)

    .fn.init()                              Alias of .fn.initialize()

Example:

    own-schema.js
    exports.schema = function(app, Schema) {
        Schema.schema = 'name-of-schema';
        Schema.driver = function(db_config) {
            ...
            return driver;
        };

        Schema.fn.initialize = function(model_config) { ... };
        Schema.fn.compile = function() {
            ...
            return ifnode_model;
        };
    };


    knex.js
    var _ = require('lodash'),
        knex = require('knex');

    exports.schema = function(app, Schema) {
        Schema.type = 'knex';
        Schema.driver = function(db_config) {
            return knex(db_config);
        };

        Schema.fn.initialize = function(model_config) {
            this.table = model_config.table;
            this.driver = this._driver;
            this.all = function() {
                return this.driver(this.table);
            };
        };
        Schema.fn.compile = function() {
            return this;
        };
    };
