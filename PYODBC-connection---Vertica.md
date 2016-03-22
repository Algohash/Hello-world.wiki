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