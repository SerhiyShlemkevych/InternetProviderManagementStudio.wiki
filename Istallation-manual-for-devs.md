## Istallation requirements
* [Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
* [Microsoft SQL Server 2012, Microsoft SQL Server Management Studio 2012 or above](https://www.microsoft.com/en/server-cloud/products/sql-server/)

## Istallation steps
1. Clone this repository into desired folder. [// how to clone repository](https://help.github.com/articles/cloning-a-repository/)
2. Create database on your server and name it **InternetProviderManagementStudio**. [//how to create database](https://msdn.microsoft.com/en-us/library/ms186312(v=sql.110).aspx)
3. Open InternetProviderManagementStudio solution in Visual Studio (file is located inside clonned repository folder).
4. Open properties for Ipms.Database project.
5. Set up connection to your newly-created database _(step #2)_.
6. Run 3 three files in this specific order **create.sql -> procs.sql -> insert.sql**.
7. Open App.config file which is located in the root of Ipms.UI project.
8. Edit default connection string (see screenshot) an set it values to connect your database _(step #2)_. [//More abou connection strings](http://www.connectionstrings.com/sqlconnection/)
9. Now you can run Ipms.UI project. For authentication 3 test users are provided (see below this manual).