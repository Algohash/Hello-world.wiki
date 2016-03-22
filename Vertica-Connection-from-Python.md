##Vertica driver  
Install Vertica Python using pip
> pip install vertica-python  

### Make connection
> import vertica_python as vpy  
> conn_info = {'host':'server', 'port':5433, 'user':'uid', 'password':'pwd', 'database':'Analytics', 'read_timeout':600}  
> vconnection = vpy.connect(**conn_info)  
> vcur = vconnection.cursor()  
> sql="select * from table"  
> vcur.execute(sql)  

To the fetch the data and display it
> vcur.fetchall()  

If you want to have it read as a data frame, you may want to install pandas package. Please see [How to install pandas](https://github.com/Algohash/Hello-world/wiki/Installing-Python-package---numpy,-scipy,-pandas,-ipython)
> import pandas as pd  
> data_df = pd.read_sql(sql, vconnection)  

Once all done, close the connection.  
> vconnection.close()

