## Extensions
Extensions is similar to `node_modules`. Can creating special and independent modules for application.

Have same rules of initializing and usage as node module. Plug in by application instance method `app.require` (or `app.ext` and `app.extension`)

### Example

Simple extension file:

    // extensions/error-throw.js
    
    module.exports.error = function(error_message) {
        throw new Error(error_message);
    };
    
Application file:

    // app.js
    
    var ifnode = require('ifnode'),
        app = ifnode();
    
    app.ext('error-throw').error('boom') // throw error
    