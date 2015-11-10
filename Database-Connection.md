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

### Fetch Data

    $database = new ApineDatabase();
    $result = $database->select('select * from apine_users where `register_date` > "2015-08"');

The select method returns an array with every matching rows.

### Insert Data

    $database = new ApineDatabase();
    $result = $database->insert("apine_users", array(
        "username" => "Youmy001",
        "password" => "HASHEDPASSWORD",
        "email" => "teasdale.t@kitaiweb.ca"
    ));

The insert method requires the table name and an associative array of each field and their values. The insertion returns the id of the newly inserted row.

### Update Data

    $database = new ApineDatabase();
    $result = $database->update("apine_users", array(
        "email" => "teasdale.t@kitaiweb.ca"
    ), array("id" => 5));

The update method requires three arguments : a table name, a condition associative array and an associative array with new values.

### Delete Data

    $database = new ApineDatabase();
    $result = $database->delete("apine_users", array(
        "id" => 5
    ));

The row deletion requires a table name and a condition associative array. It returns `true` on success.

## Prepared Queries

In addition to support for basic operations, the Database modules has basic support for prepared queries. It uses three methods that allows to create, execute, reuse and close prepared queries.

### Prepare Query

The prepare method allows to create a new prepared query. Instead of returning the statement, the module returns a reference id and stores the query for later access.

    $query_id = $database->prepare("select * from apine_users where `email` = ?");

### Execution and reuse Query

The execution method allows to execute a query from a reference id. If it is called without a reference id, the most recent query is executed.

    $result = $database->execute(array("teasdale.t@kitaiweb.ca"), $query_id);

### Close Query

To close a query call the closeCursor method with a reference id. If it is called without a reference id, the most recent query is closed.

    $database->close_cursor($query_id);

## Other methods

`$database->exec($query)`

Allows to execute any query and get raw output from PDO.

`$database->last_insert_id()`

Fetch the id of the last inserted row.

`$database::quote($string)`

Quote a string for use in a SQL query following PDO standards.
