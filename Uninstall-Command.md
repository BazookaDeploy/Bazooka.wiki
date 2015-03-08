The **uninstall** command specifies a package to uninstall and takes the following parameters

- **application** , or simply **-a** is required and is used to set the package name to uninstall
- **version**, or **-v** is required and specifies the version to uninstall
- **directory**, or **-d** is required and sets the directory where the application is installed
- **configuration**, or **-c** is required and specifies the configuration to use when uninstalling the application
- **parameters**, or **-p** is required and specifies  the parameters to pass to the uninstall scripts if there is any

An example command line can be

    Bazooka.CLI.exe uninstall
                    -a YourApp
                    -v 1.0.0
                    -d C:\test
                    -c Test
                    -p "username=user" "password=password" 