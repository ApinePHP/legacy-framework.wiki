# APIne Framework Wiki

APIne is a simple to use modular MVC Framework ready for the IotT (Internet of the Things). It intends to be a general purpose framework and API providing session management, authentication, routing, and DAL abstraction without including useless tools.

The most notable features include a conplete session manager (login, logout, registration and password restoration) with basic users and permissions and a database abstraction layer that prevents you to write every queries.

## Requirements
* PHP 5.4.0 or greater
* MySQL 5
* Apache 2.4
* mod_rewrite

The project must be set in a virtual host that allows rewrites for the routes to work.

## Installation

1. Clone this project in your working directory 

    `$git clone https://github.com/Youmy001/apine_framework.git`

2. Setup a virtual host for the project directory that allow rewrite rules
3. Import `resources/apine_sql_tables.sql` into your database. This file includes the instructions to create the tables needed by the framework.
4. Edit the `Database` section in `config.conf` to include connection to your database. Check the [wiki](https://github.com/Youmy001/apine_framework/wiki) for more informations on configuration 
5. Open your browser and go to your virtual host address. APIne Framework is now ready to work.

## Framework Documentation
* [How to Write Controllers](https://github.com/Youmy001/apine_framework/wiki/Controllers)
* [How to Write Views](https://github.com/Youmy001/apine_framework/wiki/views)
* [Advanced Routing with Routes](https://github.com/Youmy001/apine_framework/wiki/Routes)
* [How to deal with Entity Model](https://github.com/Youmy001/apine_framework/wiki/Entity-Model)
* [Manage Lazy Loading on User Defined Entity Models](Https://github/Youmy001/apine_framework/wiki/Entity-Lazy-Loading)
