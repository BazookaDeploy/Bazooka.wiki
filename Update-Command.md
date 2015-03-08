The **update** command combines the uninstall and install command removing an installed version and installing the new version in the same directory

- **application** , or simply **-a** is required and is used to set the package name to update
- **version**, or **-v** is required and specifies the version to update
- **directory**, or **-d** is required and sets the directory where the application is going to be updated
- **configuration**, or **-c** is required and specifies the configuration to use when updating the application
- **repository**, or **-r** is required and specifies the repository containing the package to update( this can be a nuget gallery or a directory)
- **parameters**, or **-p** is required and specifies  the parameters to pass to the install scripts if there is any

An example command line can be

    Bazooka.CLI.exe update
                    -a YourApp
                    -v 1.0.0
                    -d C:\test
                    -c Test
                    -r http://nugetgallery/api/v2/
                    -p "username=user" "password=password" 