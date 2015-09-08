1. Create folder for you awesome application:

    MacOS / Linux:
    ```bash
    mkdir awesome_application
    cd awesome_application
    ```

2. Make `package.json` file:

    2.1 Type command:
    ```bash
    npm init
    ```

    2.2 Fill information about you awesome application:
    ```
    name: (awesome_application) Awesome Application!
    version: (1.0.0)
    description: My first Awesome Application using ifnode!
    entry point: (index.js) app.js
    test command: 
    git repository: 
    keywords: 
    author: 
    license: (ISC)
    ```

3. Install `ifnode`:
    ```bash
    npm install ifnode --save
    ```

4. Create `app.js` file:

    ```javascript
    var ifnode = require('ifnode'),
        awesome = ifnode({
            name: 'Awesome Application',
            alias: 'awesome'
         });

    awesome.run();
    ```

5. You have working application!

6. Check [[docs|Home]] to know more possibilities.