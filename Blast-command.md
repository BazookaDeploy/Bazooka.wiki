The **blast** command is a simplified version of the uninstall command which takes less parameters

- **directory**, or **-d** is required and sets the directory where the application is installed
- **parameters**, or **-p** is required and specifies  the parameters to pass to the uninstall scripts if there is any

An example command line can be

    Bazooka.CLI.exe blast
                    -d C:\test
                    -p "username=user" "password=password" 