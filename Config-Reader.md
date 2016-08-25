The Configuration Reader allows to access the configuration from inside the project. It automates the validation and the writing process which makes it a great alternative to manual parsing and writing of configuration files. The class loads the `config.ini` file located at the root of the project's directory.

> Before trying to fetch strings from the configuration, it is recommended to have some knowledge about [available configuration options](https://github.com/Youmy001/apine_framework/wiki/Application-configuration).

## Example

    $config_value = Apine\Core\Config::get('runtime', 'mode'); // [runtime][mode] returns "development" by default
    Apine\Core\Config::set('runtime', 'mode', 'production'); // Set [runtime][mode] to "production"