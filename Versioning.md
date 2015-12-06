An application built around the APIne Framework as two version numbers. There's a version number for the framework itself and one for the application. The application version number is in the `VERSION` file located on the root of the project.

## Access version numbers

The `ApineVersion` class allows to fetch version numbers for both the framework and the application

### Exemple

    // Fetch the version of the framework
    $kernel_version = ApineVersion::framework();
    
    // Fetch the version of the application
    $application_version = ApineVersion::application();

## Version Number Format

The format allowed by `ApineVersion` follows semantic versioning. Look the following link for more information on semantic versioning : [http://semver.org/](http://semver.org/)

## Module Version

It is also possible to apply a version number to a module in the modules folder. Create a file named `VERSION` in the folder of the said module and write a valid version number inside the file. The version number will be accessible from the `module` method of the `ApineVersion` class.

    // Fetch the version of a module
    $module_version = ApineVersion::module('user');