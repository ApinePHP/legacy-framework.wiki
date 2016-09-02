![](http://i.imgur.com/LW2VRRV.png)
# About APIne Framework

APIne is a simple to use modular MVC Framework ready for the IoT (Internet of Things). It intends to be a general purpose framework and API providing session management, authentication, routing, and database abstraction without including useless tools. APIne lets you work without imposing too much. Using APIne, developers can then focus on writing important features.

APIne is a two-in-one type of framework. It is able to be a website or a web service. A single APIne installation can even manage both at the same time – being both a website and a web service.

## What is MVC?

MVC or Model-View-Controller is a architectural pattern mainly used for web applications. It seperates the way data are managed from its output representation, and the way input are captured and the commands to models and views. In PHP, this pattern solves the the problem of getting a good structure to work on. 

On APIne Framework, **Model** represents the way data are managed, **View** is the output representation, and **Controller** commands both the **Model** and the **View**. 

# Requirements

- PHP 5.4 or greater;
- MySQL 5;
- Apache 2.4 with *mod_rewrite* and *filter_modules* active.

# Quick Start

Installing APIne is rather easy. The best way to install is through its Composer package. 

Add the following line to your composer.json file :

    “youmy001/apine-framework”: “~1.*”

Or use the following command :

    composer require youmy001/apine-framework
    
Next, create a new database for APIne if you don't already have one then, execute the assistant in a web browser (`http://[domain_name_of_your_project]/vendor/youmy001/apine-framework/install.php`) and follow the instruction on screen.

## Framework Documentation

* [Requirements & Installation](https://github/Youmy001/apine-framework/wiki/Installation)
* [Connection to the Database](https://github.com/Youmy001/apine-framework/wiki/Database-Connection)
* [Application Configuration](https://github.com/Youmy001/apine-framework/wiki/Application-configuration)
* [How to use Controllers](https://github.com/Youmy001/apine-framework/wiki/How-To-Use-Controllers)
* [How to use Views](https://github.com/Youmy001/apine-framework/wiki/How-To-Use-Views)
* [Using Advanced Routing](https://github.com/Youmy001/apine-framework/wiki/Routes)
* [Use the Entity Models](https://github.com/Youmy001/apine-framework/wiki/Entity-Model)
* [Extend Users](https://github.com/Youmy001/apine-framework/wiki/Extended-Users)
* [Translations & Locales](https://github.com/Youmy001/apine-framework/wiki/Translations-and-locales)
