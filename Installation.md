# Requirements

The following are the minimum server requirements for APIne :

- PHP 5.4 or greater;
- MySQL 5;
- Apache 2.4;
- mod_rewrite;
- filter_module;

Your server must allow the use of .htaccess files and rewrites for APIne to work properly. On UNIX like servers, the www-data user should have writing permission on your project directory.

> If you are using another web server (nginx, lighttpd, ...) you must modify your server's config to replace the role of the .htaccess file.

# Installation

Installing APIne is rather easy. The best way to install is through its Composer package. APIne Framework is available as a Composer Package on Packagist as well as a stand-alone library.

## Using Composer

Add the following line to your composer.json file :

    “youmy001/apine-framework”: “~1.*”

Or use the following command :

    composer require youmy001/apine-framework

## As a Stand-alone Library

Clone APIne's repository in your working directory using the following command:

    git clone https://github.com/youmy001/apine-framework.git

# Start a Project

Fist of all, APIne will need to write to your project directory during and after the configuration. You though need to make sure PHP has writing permissions to your project's directory before running the configuration assistant. If you are developing in a Windows environment, PHP already has these permissions. On UNIX-like system, you will need to explicitly provide these permissions. Per example, you can change the permission level using the chmod command  on your project directory: `chmod -R 777`.

Next, you will need to create a new database for your project if you don't have one already. The configuration assistant will ask for information on how to connect to that database. Please note that if PHP is unable to connect to that database you will not be able to complete the configuration procedure and the framework will not be able to work properly.

When you are ready, execute the assistant in a web browser located at `http://[domain_name_of_your_project]/[path_to_apine]/install.php` and follow the instruction on screen. The assistant will help you create the basic entries in the config, generate an empty locale, generate the .htaccess file, generate the index.php file and automatically download the latest version of Composer if you are executing the assistant from APIne as a stand-alone library.

## Install Composer on a Stand-alone APIne

If you choose to use APIne as a stand-alone library, Composer will not be available after cloning the project.

If you are executing the assistant from APIne as a stand-alone library, it will automatically download the latest version of Composer and write a json file listing the dependencies required for APIne Framework to work properly.

After running the assistant, run the following command to install dependencies :

    php composer.phar install