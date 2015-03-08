The **install** command specifies a package to install and takes the following parameters

- **application** , or simply **-a** is required and is used to set the package name to install
- **version**, or **-v** is required and specifies the version to install
- **directory**, or **-d** is required and sets the directory where the application is going to be installed
- **configuration**, or **-c** is required and specifies the configuration to use when installing the application
- **repository**, or **-r** is required and specifies the repository containing the package to install ( this can be a nuget gallery or a directory)
- **parameters**, or **-p** is required and specifies  the parameters to pass to the install scripts if there is any

An example command line can be

    Bazooka.CLI.exe install
                    -a YourApp
                    -v 1.0.0
                    -d C:\test
                    -c Test
                    -r http://nugetgallery/api/v2/
                    -p "username=user" "password=password" 