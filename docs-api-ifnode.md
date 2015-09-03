Module:

    ifnode([options: Object])

Options:

    alias: String             "Nice" name of application                                      [optional]  By default: equal to id
    project_folder: String    Full path to application root project folder                    [optional]  By default: equal to process.argv[1]
    environment: String       Name of application config (folder ${project_folder}/config)    [optional]

    projectFolder             Alias of option .project_folder
    env: String               Alias of option .environment

Example:

    var app = ifnode({
            project_folder: __dirname,
            alias: 'application',
            env: 'dev'
       });
