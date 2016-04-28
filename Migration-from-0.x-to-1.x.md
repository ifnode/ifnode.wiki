## Migration from 0.x version to 1.x

### Added `app.register` and plugins system
Starts from version `1.x` from `ifnode` core removed all external modules: databases drivers (as `mongoose`, `knex`), authenticate module, etc.

For migrate to version `1.x`, they must imports as separate modules by `app.register` method in main file.

Example:

```javascript
// app.js
'use strict';

const argv = require('optimist').argv;
const env = argv.env || 'local';
const ifnode = require('ifnode');
const app = ifnode({
    project_folder: __dirname,
    env
});

app.register([
    'ifnode-auth', // external module from node_modules
    'my-knex-driver' // internal module from application extensions
]);

app.run();
```

_Read more about `app.register` **[[here|docs/api/app#methods]]** and `ifnode` plugins system **[[here|docs/app/plugins]]**_

### Changes in config definition
Start from version `1.x` several attributes of config was changed.

  1. Added `application.express` attribute for define specialized options for `express` module
  2. Changed behaviour of `db` attributes: option `type` renamed to `schema`

Example:

Old config:
```javascript
module.exports = {
    application: {
        view_engine: 'jade',
    }
    db: {
        type: 'knex',
        config: {
            // same options
        }
    }
};
```

New config:
```javascript
module.exports = {
    application: {
        express: {
            'view engine': 'jade'
        },
    }
    
    db: {
        schema: 'knex',
        config: {
            // same options
        }
    }
};
```

_Read more about `application` attribute in config **[[here|docs/app/config#application]]** and about config in general **[[here|docs/app/config]]**_

### Changes in `app.Model`
Start from version `1.x` in `app.Model` for select required schema need use `db` property in `app.Model` options.

Example:

```javascript
// models/webuser.js

const app = require('ifnode')();
const WebUserModel = app.Model({
    name: 'webuser'
}, {
    db: 'virtual'
});

// ...
```

_Read more about `app.Model` **[[here|docs/api/app/model]]**_

### Changes in `app.Controller`

  1. Removed `.action` method.
  2. Default controller name generated from controller path

_Read more about `app.Controller` **[[here|docs/api/app/controller]]**_