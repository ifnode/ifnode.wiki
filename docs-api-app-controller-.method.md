### Parameters:

Argument | Description | Default
:-------- | :----------- | :-------
method | Name of method. Current available: get, post, put, patch, delete | -
path | Next part of url. Check [here](http://expressjs.com/4x/api.html#router.METHOD). Instead of express's variant of set, cannot be regular expression | `/`
options | Special options for route | Equal to controller's options
callback | Handler(s) of request

"Syntax sugar" for `.method()`:

    .get()
    .post()
    .put()
    .patch()
    .delete()
    .del()