### Make Controller

To create new controller application instance has method `Controller`. Simple example:
```
var app = require('ifnode')(),
    MainController = app.Controller(/* options */);
```

### Create controller options

**name** (optional, type: String, default: uid): unique name of controller. By name can get controller: `app.controllers.name`

**root** (optional, type: String, default: '/'): root of controller route

**access** (optional, type: String, default: '*'): access roles to controller's routes

**ajax** (optional, type: Boolean): if true - accept only ajax request, if false - accept only not ajax request, if not set - accept both (for redefine use '*')

Notes:
`access` and `ajax` options inherit for all controller routes and can be change in route method

### Usage example
```
var app = require('ifnode')(),
    CatsModel = app.models.cats,
    CatsController = app.Controller({
        name: 'cats',
        root: '/api/cats',
        ajax: true,
        access: '@'
    });

CatsController.get('/:id', function(request, response) {
    CatsModel.findOne({ id: request.params.id }, function(err, cat) {
        response.ok(cat);
    });
});
CatsController.post(function(request, response) {
    var cat_data = request.data;

    CatsModel.create(cat_data, function(err, cat) {
        response.ok(cat);
    });
});

CatsController
    .accessDenied(function(request, response) {
        response.fail({ message: 'Access Denied' });
    });
    .onlyAjax(function(request, response) {
        response.fail({ message: 'Only AJAX request' });
    })
    .notFound(function(request, response) {
        response.fail({ message: 'Not Found' });
    });

CatsController.end();
```

