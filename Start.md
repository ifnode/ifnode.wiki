# Install

```
npm install ifnode --save
```

#Basic application structure:
    application_name/
    |
    |-- config/
    |   |   ...
    |   `-- local.js
    |
    |-- protected/
    |   |-- components/
    |   |-- migrations/
    |   |-- controllers/
    |       |   ...
    |       `-- ~.js
    |   |-- models/
    |   `-- views/
    |       |   ...
    |       |-- index
    |
    |-- public/
    |
    `-- app.js

# app.js

```
var ifnode = require("ifnode"),
    application = ifnode({
        alias: "app",
        name: "Awesome application!"
    });

application.run(function(config) {
    console.log("Server listening on port %d in %s mode", config.site.local.port, config.environment);
});
```
when `ifnode` invoked will be created new instance of application which saved in module and can get that instance need invoke:
```
var application = require("ifnode")(alias); 
```

default alias is first created application

# API Reference
## initialize application config
```
environment: check project config (default: local)
project_folder (projectFolder): path to project folder (default: folder, where node_modules/ifnode)
```

## app.run([function...])
Bind and listen for connections on the given host and port from config