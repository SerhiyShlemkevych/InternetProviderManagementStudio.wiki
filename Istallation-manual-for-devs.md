## Istallation requirements
* [Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
* [Microsoft SQL Server 2012, Microsoft SQL Server Management Studio 2012 or above](https://www.microsoft.com/en/server-cloud/products/sql-server/)

## Istallation steps
Step 1. Clone this repository into desired folder. [// how to clone repository](https://help.github.com/articles/cloning-a-repository/)

Step 2. Create database on your server and name it **InternetProviderManagementStudio**. [//how to create database](https://msdn.microsoft.com/en-us/library/ms186312(v=sql.110).aspx)

Step 3. Open InternetProviderManagementStudio solution in Visual Studio (file is located inside clonned repository folder).

![](http://s7.postimg.org/femfs6dmz/image.jpg)

Step 4. Open properties for Ipms.Database project.

![](http://s30.postimg.org/6spll6vkh/image.jpg)

Step 5. In Debug section open 'Edit' and set up connection to your newly-created database _(step #2)_. **Copy generated connection string!**

![](http://s24.postimg.org/egulisnzp/image.jpg)

Step 6. Open App.config file which is located in the root of Ipms.UI project.

![](http://s29.postimg.org/w1kodnqo7/image.jpg)

Step 7. Replace default connection string`s connectionString value with the copied in _step #5_ (see screenshot). [//More about connection strings](http://www.connectionstrings.com/sqlconnection/)
![](http://s15.postimg.org/s1i48rq5n/image.jpg)

Step 8. Run 3 three files (located inside Ipms.Database project) in this specific order **create.sql -> procs.sql -> insert.sql**.

![](http://s30.postimg.org/knocn16xd/image.jpg)

Step 9. Set IPMS.UI as StartUp project.

![](http://i042.radikal.ru/1603/df/94ea5928218d.jpg)

Step 10. Now you can run Ipms.UI project. For authentication 3 test users are provided (see below this manual).

## Authentication data
**Login**           **Password**

ihor1970        111111

bohdan_pro   qwerty

olz                  olz123