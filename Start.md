# Install
For install `ifnode` type command
```
npm install ifnode --save
```

#Application structure
`ifnode` propose next application structure: 

    application_name/
    |-- assets/
    |-- config/
    |   |   ...
    |   `-- local.js
    |
    |-- node_modules/
    |   |   ...
    |   `-- ifnode/
    |
    |-- protected/
    |   |-- components/
    |   |-- controllers/
    |       |   ...
    |       `-- ~.js
    |   |-- extensions/
    |   |-- models/
    |   `-- views/
    |       |   ...
    |       `-- index
    |
    |-- public/
    |
    `-- app.js

#Load ifnode application
Server contains 5 parts: extensions, components, models, controllers and views

## Extensions
    |-- protected/
    |   |-- extensions/

Independent module

#Configuration file
Default configuration file:

```
module.exports = {
};
```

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
{
    name: name of application (by name can get instance of application)
    alias: alias of application (by alias can get instance of application)
    environment|env: need for associating with configuration file (optional)
    project_folder|projectFolder: path to project folder (optional. default: application folder path)
}
```

## app.run([function...])
Bind and listen for connections on the given host and port from config