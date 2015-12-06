An application built around the APIne Framework as two version numbers. There's a version number for the framework itself and one for the application. The application version number is in the `VERSION` file located on the root of the project.

## Access version numbers

The `ApineVersion` class allows to fetch version numbers for both the framework and the application

### Exemple

    $kernel_version = ApineVersion::framework(); // Fetch the version of the framework
    $application_version = ApineVersion::application(); // Fetch the version of the application
