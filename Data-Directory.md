*This a draft for our future module for database connection which will replace the Database class. Nothing of this is actual documentation of an existing module. This new module will bring better security and remove the necessity to know \*SQL to fetch, insert, update, and delete data from the database.*

### Fetch row
    $result=(new DataDirectory())->Select('apine_users')->Where(array(
        "register_date"=>"2015-08"
    ),SQL_SYMBOL_GREATER);
### Insert row
    $result=(new DataDirectroy())->Insert('apine_users')->Values(array(
        "username"=>"Youmy001",
        "password"=>"HASHEDPASSWORD",
        "email"=>"teasdale.t@kitaiweb.ca"
    ));
### Update row
    $result=(new DataDirectory())->Update('apine_users')->Where(array(
        "ID"=>5
    ))->Values(array(
        "email"=>"teasdale.t@kitaiweb.ca"
    ));
### Delete row
    $result=(new DataDirectory())->Delete('apine_users')->Where(array(
        "ID"=>5
    ));
