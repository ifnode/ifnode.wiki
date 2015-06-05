# Что такое ifnode?
ifnode - фреймворк для быстрого, удобного и легкого создания приложений на базе node.js и io.js. Создан на базе известного модуля express.js и других великолепным модулей под влиянием Ruby on Rails, Yii и других известных фреймворков.


# Изобретение колеса?
Частично да (например, [список известных фреймворков](http://codecall.net/2014/02/23/10-best-node-js-mvc-frameworks-for-javascript-developers/) для node.js), но ifnode имеет уникальную экосистему с возможностью расширения на основе плагинов. Так же он наследует многое из express.js, поэтому будет легок в изучении.


# Преимущества ifnode:
* Четкая и понятная структура серверных компонентов
* Конфигурирование приложения для разных типов сервера
* Отсутствие require-hell
* Middleware: возможность подключения прослоек из npm модулей и создание собственных прослоек
* Система маршрутизации: возможность создания контроллеров, и расширение их возможностей своими плагинами (например: ifnode-auth)
* Система доступа к базам данным: возможность создания своих моделей на основе npm модулей и создание собственных (например: ifnode-mongoose)


# Установка
Для добавления `ifnode` в ваш проект, наберите команду:
```
npm install ifnode --save
```


# Структура приложения
`ifnode` предлагает следующую организацию серверного и клиентского кода:


    application_name/
    |-- assets/
    |-- config/
    |  |  ...
    |  `-- local.[ext]
    |
    |-- node_modules/
    |  |  ...
    |  `-- ifnode/
    |
    |-- protected/
    |  |-- extensions/
    |  |-- components/
    |  |-- models/
    |  |-- controllers/
    |      |  ...
    |      `-- ~.[ext]
    |  `-- views/
    |      |  ...
    |      `-- index.[ext]
    |
    |-- public/
    |
    `-- app.[ext]


Серверная часть не ограничивается языком javascript. Вы можете писать на es6 (babel-node), coffescript, typescript и др.


# Создание простейшего приложения
Для этого в корне проекта достаточно создать один файл, содержащий следующий код:

    var ifnode = require("ifnode"),
        app = ifnode();

    app.run();


Доступ к созданному приложению:

    var app = require("ifnode")();


# Общие сведенья о загрузке компонентов серверной части
Компоненты серверной части располагаются в папке
    |-- protected/
и состоят из 5-ти частей в порядке инициализации:


* extensions
* models
* components
* controllers
* views


# Компоненты приложение ifnode
## Extensions
    |-- protected/
    |  |-- extensions/


Полный аналог модулям `node_modules/` только для вашего приложения. Написание подчиняется тем же правилам, что и обычный node-модуль.
extension не зависит от частей приложения, а только от других node-моделей. Доступ к других extension от так же не имеет.


Доступ к extension в приложении можно получить следующим образом:

    var app = require("ifnode")(),
        module_name = app.require('module_name');
    
    module_name.module_method();


## Components
    |-- protected/
    |  |-- components/


Components - это зависящий от вашего приложения компонент, который имеет возможность получения некоторой конфигурации при инициализации через файл конфигурации `config/config_file.js`. Так же имеет возможность получения моделей и контроллеров приложения.


Простой пример:


Конфигурационный файл:
    
    // config/config_file.js
    
    module.exports = {
        components: {
            first_component: {
                key: 'value'
            }
        }
    };


Файл component:

    // components/first_component.js
    
    var app = require("ifnode")(),
        first_component = app.Component({
            name: 'first_component'
        });
    
    first_component.same_method = function() {
        return this.config.key;
    };


Файл контроллера:

    // controllers/main/~.js    
    
    var app = require("ifnode")(),
        first_component = app.first_component;
    
    first_component.same_method(); // вернет 'value'


## Models
    |-- protected/
    |  |-- models/


Доступ к данным приложения.


## Controllers
    |-- protected/
    |  |-- controllers/


Система роутинга системы.


## Views
    |-- protected/
    |  |-- views/


Страницы приложения. Формат зависит от выбранного препроцессора (по дефолту jade).