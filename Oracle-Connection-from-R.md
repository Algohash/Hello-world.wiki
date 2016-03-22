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
