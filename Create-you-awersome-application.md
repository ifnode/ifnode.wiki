1. Create folder for you awesome application:
    `MacOS / Linux:`
    ```
    mkdir awesome_application
    cd awesome_application
    ```

2. Make `package.json` file:

    2.1 Type command:
    ```
    npm init
    ```

    2.2 Fill information about you awersome application:
    ```
    name: (awesome_application) Awesome Application!
    version: (1.0.0)
    description: My first Awersome Application using ifnode!
    entry point: (index.js) app.js
    test command: 
    git repository: 
    keywords: 
    author: 
    license: (ISC)
    ```

3. Install `ifnode`:
    ```
    npm install ifnode --save
    ```

4. Create `app.js` file:
    ```
    var ifnode = require('ifnode'),
        awersome = ifnode({
            name: 'Awersome Application',
            alias: 'awersome'
         });

    awersome.run();
    ```

5. You have working application!

6. Now you can create own **[[controllers|Create controller]]** and **[[models|Create model]]**.
