To deploy an application using Bazooka, you need to package your application in a nuget package.

To do it there are some things to remember:

- right-click on any config transformation and set their build action in VS to "Content" and "Copy always" to be sure they are included in the package
- do the same thing to any install and uninstall script you have ( they MUST be named Install.ps1 and Uninstall.ps1 )
- make sure all the content of the bin directory after the build is included in the package
- if you are deploying a windows service or an application instead of a web site ( make sure the config transforms match the name of your config file plus the extension ( ex: Bazooka.config -> Bazooka.Test.config ). This can be done easily by using a nuspec and specifying the name of the file