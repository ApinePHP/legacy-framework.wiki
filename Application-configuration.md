APIne Framework requires a configuration file allowing to save configuration entries for the Framework to work properly. It is actively used by most core components. The file must be named `config.ini` and located at the root of the project's directory. This files must be accessible with reading and writing permissions enabled.

> A Sample file is provided it is named `sample_config.ini`

## Available configurations per sections

### Application Identification

The application section is named `[application]` and contains these options:

- `author` : Project author name

- `default_layout` : Default view layout for project

- `description` : Project description

- `title` : Project name

### Runtime

The runtime section is named `[runtime]` and contains these options:

- `encryption_key` : A custom encryption key for the encryption component. This option is generated and managed by the application. **DO NOT create, modify or delete this option**

- `mode` : either `development` or `production`. Modifies how the Framework manages errors and exceptions.

- `route_format` : `json` or `xml`. Which route format to use. If the option is missing, the framework automatically create a json file for routes and set the option to `json`. See [Routes](https://github.com/Youmy001/apine_framework/wiki/Routes).

- `secure_session` : `yes` or `no`. Whether or not to use HTTPS when users are logged in.

- `session_lifespan` : Lifespan of a web session in seconds. `7200` (24 hours) by default.

- `token_lifespan` : Lifespan of a API token in seconds. `600` (10 minutes) by default.

- `use_api` : `yes` or `no`. Determine if the RESTful API is available for use.

- `use_composer` : `yes` or `no`. Determine if the framework should load Composer

- `use_https` : `yes` or `no`. Whether or not to allow HTTPS protocol. If set to `no`, `secure_session` won't have any effect.

- `user_class` : See [Extended Users](https://github.com/Youmy001/apine_framework/wiki/Extended-Users)

- `webroot` : Path to the APIne application from the webroot

### Date and locale

The data and locale section is named `[dateformat]` and contains these options:

- `date` : Format for a short date. See [PHP documentation](http://php.net/manual/en/function.date.php) for more details

- `datehour` : Format for a full date with hours. See [PHP documentation](http://php.net/manual/en/function.date.php) for more details.

- `hour` : Format for time. See [PHP documentation](http://php.net/manual/en/function.date.php) for more details

- `timezome` : Valid PHP timezone. Please refer to the [PHP documentation](http://php.net/manual/en/timezones.php) for a complete list of available timezones. It is used as a fallback when the framework cannot find a timezone for the remote address.

### Languages

The languages section is named `[languages]` and contains these options:

- `default` : A ISO 8601 language code representing the default language to use. Its translation json file must exists.

- `detection` : Possible values are `yes` or `no`. Indicates if language detection must be active

- `use_cookie` : Possible values are `yes` or `no`. If detection is active should the Framework look for a cookie.

### Database

The database section is named `[database]` and contains these options:

- `type` : Type of PDO connection. Usually `mysql`, `pgsql`, `sqlite`, `sqlsrv` or `odcb`

- `host` : Hostname of the server. It can be either a domain name, an IP address or a local host name.

- `dbname` : Database name. Name of the database to connect to.

- `charset` : Connection encoding. We strongly recommend `utf8`

- `username` : Database user

- `password` : Database user's password

### Mailing

The section for the primary email server is named `[mail]` and contains these options:

- `host` : Hostname of the server. It can be either a domain name, an IP address or a local hostname.

- `port` : Port to use to connect to the mailing server.

- `protocol` : Transport protocol to use when connecting to the server. It is advisable to use `ssl` or `tls`.

- `smtp_auth` : `0` or `1`. Defined if authentication is required to connection to the SMTP server.

- `smtp_username` : SMTP username

- `smtp_password` : SMTP password

- `sender_name`: *Optional* Name to send the message as. It can be overridden during execution.

- `sender_address`: *Optional* Email address to send the message as. It can be overridden during execution.