### MySQL Database Setup

##### What is MySQL?

[MySQL](https://www.mysql.com) is the most popular open-source management system for storing collective data within a structured environment known as a database.

##### What is SQL?

SQL `Structured Query Language` is the language used to communicate between the server and the database.

##### SQL Data Types (Most Common)

Type | Data
--- | ---
CHARACTER | [Read More](http://www.cs.toronto.edu/~nn/csc309/guide/pointbase/docs/html/htmlfiles/dev_datatypesandconversionsFIN.html)
VARCHAR | [Read More](http://www.cs.toronto.edu/~nn/csc309/guide/pointbase/docs/html/htmlfiles/dev_datatypesandconversionsFIN.html)
BOOLEAN |[Read More](http://www.cs.toronto.edu/~nn/csc309/guide/pointbase/docs/html/htmlfiles/dev_datatypesandconversionsFIN.html)
SMALLINT |[Read More](http://www.cs.toronto.edu/~nn/csc309/guide/pointbase/docs/html/htmlfiles/dev_datatypesandconversionsFIN.html)
INTEGER or INT |[Read More](http://www.cs.toronto.edu/~nn/csc309/guide/pointbase/docs/html/htmlfiles/dev_datatypesandconversionsFIN.html)
More... |[Discover](http://www.cs.toronto.edu/~nn/csc309/guide/pointbase/docs/html/htmlfiles/dev_datatypesandconversionsFIN.html)
 
##### MySQL Server 

There are a variety of different ways of hosting a MySQL Server, but most popular is using [XAMPP](https://www.apachefriends.org/index.html) or a third party hosting site.

**XAMPP is a completely free, easy to install Apache distribution containing MariaDB, PHP, and Perl. The XAMPP open source package has been set up to be incredibly easy to install and to use.**

Download [XAMPP](https://www.apachefriends.org/index.html) their [Download Page](https://www.apachefriends.org/download.html) and proceed through the installation process.

Once [XAMPP](https://www.apachefriends.org/index.html) is fully installed on your system, you will want to run the application as seen here![here](https://image.prntscr.com/image/9w8ZTuBjR4_fvAviEHdUIA.png)

Once [XAMPP](https://www.apachefriends.org/index.html) is running, you will want to install both the APACHE and MYSQL service, you can do that as seen [here](https://image.prntscr.com/image/sv5bHoOdRVWPxwPfozvyJQ.png)!

`You will need to make sure you have Ports: **3306-3307* **OPEN**. If you're unsure on how to **OPEN** network ports, please refer to [here](https://technet.microsoft.com/en-us/library/ms345310(v=sql.100).aspx).

Once your APACHE and MYSQL service is running and installed properly, you will want to download a MySQL database controlling application. Or alternatively you can use [phpMyAdmin](https://www.phpmyadmin.net/).

**Popular MySQL database controlling applications**
- [MySQL WorkBench](https://www.mysql.com/products/workbench/)
- [HeidiSQL](https://www.heidisql.com/)
- [Navicat](https://www.navicat.com/en/products/navicat-for-mysql)
- [More...](https://www.slant.co/topics/53/~best-mysql-client-applications-for-windows)

Once you've installed your desired application, you will want to connect to you **MySQL Server** in the presented case.
- **Host:** 127.0.0.1 
- **Port:** 3307 
- **User:** Root 
- **Password:** N/A

Under your connection details `localhost:3307`, right click and select **Create new** then select **Database**. You will be prompted to type in a desired `database` name and to setup your first table.

Find out more [here](https://dev.mysql.com/doc/refman/5.5/en/creating-tables.html) on how to properly setup your first MySQL Database Table.

[Go Back](https://github.com/jackmsimo/iExtDB/wiki)