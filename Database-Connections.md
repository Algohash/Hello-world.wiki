# Oracle Connection from Python
Install the cx_Oracle package
> pip install cx_Oracle

If there is an error
>     cx_Oracle.c:10:10: fatal error: 'oci.h' file not found
>     #include <oci.h>
>              ^
>     1 error generated.
>     error: command 'clang' failed with exit status 1

You might have to download Instant Client SDK package from Oracle [Oracle Client](http://www.oracle.com/technetwork/topics/intel-macsoft-096467.html) and copy the sdk directory into $ORACLE_HOME

Also make sure
> export ORACLE_HOME = /oracle/directory  
> export LD_LIBRARY_PATH = $ORACLE_HOME  
> EXPORT LYLD_LIBRARY_PATH = $ORACLE_HOME/lib

Once this is done, you can make the connection and query the DB.
> import cx_Oracle as ora  
> oConn = ora.connect('uid/pwd@server:port/db')  
> cur=oConn.cursor()  
> sql="select * from table"  
> cur.execute(sql)  
> cur.fetchall()

If you want to have it read as a data frame
> data_df = pd.read_sql(sql, oConn)

#Vertica Connection from Python

##Vertica driver  
Install Vertica Python using pip
> pip install vertica-python

### Make connection
> import vertica_python as vpy

> conn_info = {'host':'server', 'port':5433, 'user':'uid', 'password':'pwd', 'database':'Analytics', 'read_timeout':600}

> vconnection = vpy.connect(**conn_info)

> vconnection.close()

##PYODBC connection
Using a general `pyodbc` driver, you can connect to Vertica. First install unixODBC for mac and then `pyodbc`  
`brew install unixODBC`  
`pip install pyodbc`  

Then download vertica client driver from [Vertica Driver](https://my.vertica.com/download/vertica/client-drivers/). Choose the driver version that suits your Vertica. Most of the times the older driver would work with the latest Vertica. 
In the terminal, type in the following commands  
`mkdir -p ~/Library/ODBC/vertica`  
`cd ~/Library/ODBC/vertica`  

Unpack the client driver into this directory.   
`tar -xzf ~/Downloads/vertica-odbc-7.0.1-0.64.mac.tar`  

In case if this unpacking creates `opt` and then another `vertica` directory, you may want to skip those tow lever of directory by using the below command when tarring  
``tar -xzf ~/Downloads/vertica-odbc-7.0.1-0.64.mac.tar --strip=2`  

This would create four directories inside `vertica`   
`bin     include java    lib`  

Then create `odbc.ini` and odbcinst.ini` in case if they are not already there in ~/Library/ODBC

`nano odbc.ini`  
its content should have  
`[ODBC Data Sources]`  
`Vertica = Vertica`  
  
`[DEFAULT]`  
`DRIVER=Vertica`  
  
`[Vertica_Prod]`  
`Driver = /Library/ODBC/vertica/lib/libverticaodbc.dylib.7.0.1`  
`Servername = <servername>`  
`Database = <dbname>`  
`Port = 5433`  
`UID = <uname>`  
`PWD = <pwd>`  
`Locale = en_GB`  

The content of `odbcinst.ini` should read  
`[ODBC Drivers]`  
`Vertica = Installed`  
  
`[Vertica_Prod]`  
`Description = HP Vertica ODBC Driver`  
`Driver      = /Library/ODBC/vertica/lib/libverticaodbc.dylib.7.0.1`  
  
`[Vertica]`  
`Driver = /Library/Vertica/ODBC/lib/libverticaodbc.dylib`  

If you noticed I've pointed the Driver to /Library/ODBC rather than $HOME/Library/ODBC. This is because the unixODBC by default points to the \Library\ODBC directory. Therefore create a softlink of these files into /Library/ODBC directory

`cd \Library\ODBC`  
`ln -s $HOME\Library\ODBC\vertica vertica`  
`ln -s $HOME\Library\ODBC\odbc.ini odbc.ini`  
`ln -s $HOME\Library\ODBC\odbcinst.ini odbcinst.ini`  

Now its all set! Lets test it.

`import pyodbc`  
`ds=pyodbc.dataSources()`  
`db = pyodbc.connect("DSN=Vertica_Prod")`  
`cursor = db.cursor()`  
`sql="SELECT CURRENT_TIMESTAMP"`  
`cursor.execute(sql)`  
`rows = cursor.fetchall()`  
`for row in rows:`  
    `print row`  
  
Then close the connection.  
`cursor.close`  
  
# Oracle Connection from R
There are three ways to connect to Oracle from R
* RJDBC
* RODBC
* ROracle

## RJDBC connection
`install.packages("RJDBC")`

`intall.packages("rJava")`

`library(RJDBC)`

`library(rJava)`

Download RJDBC driver from Oracle [Oracle JDBC](http://www.oracle.com/technetwork/database/enterprise-edition/jdbc-112010-090769.html). Place it any directory which you can access from R

`oDriver = JDBC(driverClass="oracle.jdbc.OracleDriver", classPath="/path/to/driver/ojdbc7.jar")`

`ifa <- dbConnect(oDriver, "jdbc:oracle:thin:@<server>:1521:db", "uname", "pwd")`

Then you can use the connection 'ifa' to query

Example
`data = dbGetQuery(ifa, "select * from x")`

### Possible errors
In case during the JDBC call to the driver, if you get an error  
`Error in .jfindClass(as.character(driverClass)1) : class not found`  
then in the command line(not in R) execute  

`R CMD javareconf`

Then in R, execute   
`install.packages("rJava")`  
`install.packages("RJDBC")`  
and follow the above mentioned steps. It should work.
