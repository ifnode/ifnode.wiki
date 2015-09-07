## Extensions
Extensions is similar to `node_modules`. Can creating special and independent modules for application.

Have same rules of initializing and usage as node module. Plug in by application instance method `app.require` (or `app.ext` and `app.extension`)

### Example

Simple extension file:

```javascript
// extensions/error/index.js
module.exports.err = require('./err');
module.exports.throw = require('./throw');

// extensions/error/throw.js
var err = require('./err');

module.exports = function(error_message) {
    throw err(error_message);
};
// extensions/error/err.js
module.exports = function(error_message) {
    return new Error(error_message);
};

```
    
Application file:

```javascript
// app.js    
var ifnode = require('ifnode'),
    app = ifnode();

app.ext('error-throw').throw('boom') // throw error boom
app.ext('error-throw/err')('boom') // returns Error instance boom
```