##Vertica driver  
Install Vertica Python using pip
> pip install vertica-python

### Make connection
> import vertica_python as vpy

> conn_info = {'host':'server', 'port':5433, 'user':'uid', 'password':'pwd', 'database':'Analytics', 'read_timeout':600}

> vconnection = vpy.connect(**conn_info)

> vconnection.close()

