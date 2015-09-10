The database module's goal is to ease off management of connections to database and provides minimal interfaces to simplify how your project interacts with the database. The database module is part of the core package and is used by the entity model for database interactions. Despite being minimal, it is suited for any uses.

> The Database module currently only supports connections using a MySQL compatible syntax.

> The Database module uses the PDO extention PHP. Therefore PDO must be installed with the required drivers and being active. It normaly is as of PHP 5.4.

## Configuration

The modules comes with six mandatory entries in the configuration file. These are : `type`, `host`, `dbname`, `charset`, `username` and `password`.

- `type` : Type of PDO connection. Usually `mysql`, `pgsql`, `sqlite`, `sqlsrv` or `odcb`;
- `host` : Host name of the server. It can be either a domain name, an IP address or a local host name.
- `dbname` : Database name. Name of the database to connect to.
- `charset` : Connection encoding. We strongly recommend `utf8`
- `username` : Database user
- `password` : Database user's password

## Basic Usage

### Fetch data

    $database = new Database();
    $result = $database->select('select * from apine_users');

The select returns an array with every matching rows.