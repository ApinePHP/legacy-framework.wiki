APIne Framework comes with a configuration file allowing to save configuration entries for the Framework to work properly. It is actively used by most core components and by some extentions. The file is named `config.ini` and is located at the root of the project's directory. This files must be accessible with reading and writting permissions enabled.

## Available configurations per sections

### Application Identification

The application section is named `[application]` and contains these options:

- `title` : Project name

- `author` : Project's author name

- `description` : Project description

- `default_layout` : Default view layout for project

### Runtime

The runtime section is named `[runtime]` and contains these options:

- `mode` : either `development` or `production`. Modifies how the Framework manages errors and exceptions.

- `user_class` : See [Extended Users](https://github.com/Youmy001/apine_framework/wiki/Extended-Users)

- `encryption_key` : A custom encryption key for the encryption component. This option is generated and managed by the application. **DO NOT create, modify or delete this option**

- `secure_session` : `yes` or `no`. Whether or not to use HTTPS when users are logged in.

### Date and locale

The data and locale section is named `[dateformat]` and contains these options:

- `timezome` : Valid PHP timezone. Please refer to the [PHP documentation](http://php.net/manual/en/timezones.php) for a complete list of available timezones.
- `datehour` : Format for a full date with hours. See [PHP documentation](http://php.net/manual/en/function.date.php) for more détails.
- `date` : Format for a short date. See [PHP documentation](http://php.net/manual/en/function.date.php) for more details
- `hour` : Format for time. See [PHP documentation](http://php.net/manual/en/function.date.php) for more details

### Languages

The languages section is named `[languages]` and contains these options:

- `detection` : Possible values are `yes` or `no`. Indicates if language detection must be active
- `use_cookie` : Possible values are `yes` or `no`. If detection is active should the Framework look for a cookie.
- `default` : A ISO 8601 language code representing the default language to use. Its translation json file must exists.

### Database

The database section is named `[database]` and contains these options:

- `type` : Type of PDO connection. Usually `mysql`, `pgsql`, `sqlite`, `sqlsrv` or `odcb`;
- `host` : Host name of the server. It can be either a domain name, an IP address or a local host name.
- `dbname` : Database name. Name of the database to connect to.
- `charset` : Connection encoding. We strongly recommend `utf8`
- `username` : Database user
- `password` : Database user's password