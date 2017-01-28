### Download and install [Oracle Java SE JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)
```
java -version
java version "1.8.0_121"
Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode
```

### Install [Anaconda](https://www.continuum.io/downloads) (optional). 
Anaconda is a python package manager. It is a package bundle that maintains all the necessary packages in one place. It is easy to update and change packages within Anaconda.
Set the environment variables pointing to the Anaconda python rather than the MAC default python.
```
export ANACONDA_ROOT=/Users/xxx/anaconda 
export PATH="$ANACONDA_ROOT/bin:$PATH"
```
Once this is done typing `python` in terminal should return something like this
```
>>>python
`Python 3.5.2 |Anaconda 4.2.0 (x86_64)| (default, Jul  2 2016, 17:52:12) 
[GCC 4.2.1 Compatible Apple LLVM 4.2 (clang-425.0.28)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
```

Next step is to install spark. 
### Download [Spark](http://spark.apache.org/downloads.html) from the link. 
Download which ever version you are interested in. 
Its a tar.gz file which need to be unzipped.

`
tar -xzvf spart-x.x.tar.gz
`
Once extracted it will create a directory named as the tar.gz file but without the extention. 

```
cd spark-x.x
./bin/spark-shell
```
It should kick off spark, if it is installed correctly
```
g4j:WARN No appenders could be found for logger (org.apache.hadoop.metrics2.lib.MutableMetricsFactory).
log4j:WARN Please initialize the log4j system properly.
log4j:WARN See http://logging.apache.org/log4j/1.2/faq.html#noconfig for more info.
Using Spark's repl log4j profile: org/apache/spark/log4j-defaults-repl.properties
To adjust logging level use sc.setLogLevel("INFO")
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 1.6.3
      /_/

Using Scala version 2.10.5 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_121)
Type in expressions to have them evaluated.
Type :help for more information.
Spark context available as sc.
17/01/28 00:12:32 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/01/28 00:12:32 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/01/28 00:12:33 WARN ObjectStore: Version information not found in metastore. hive.metastore.schema.verification is not enabled so recording the schema version 1.2.0
17/01/28 00:12:34 WARN ObjectStore: Failed to get database default, returning NoSuchObjectException
17/01/28 00:12:34 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/01/28 00:12:34 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/01/28 00:12:36 WARN ObjectStore: Version information not found in metastore. hive.metastore.schema.verification is not enabled so recording the schema version 1.2.0
17/01/28 00:12:36 WARN ObjectStore: Failed to get database default, returning NoSuchObjectException
SQL context available as sqlContext.

scala> 
```
### Setting up env variables
Setting up the environment variables for the spark would enable calling `spark shell` or `pyspark` from anywhere. 
Your `.bash_profile` should read something like this
```
export SPARK_HOME=/Users/xxxxx/spark-x.x/
export PATH="$SPARK_HOME/bin:$PATH"
export PYTHONPATH="$SPARK_HOME/python:$PYTHONPATH"

export PYSPARK_DRIVER_PYTHON=$ANACONDA_ROOT/bin/ipython
export PYSPARK_DRIVER_PYTHON_OPTS='notebook'
export PYSPARK_PYTHON=$ANACONDA_ROOT/bin/python
```

We now have setup spark and pyspark, where the python being pointed to is from Anaconda. You can change the python version in anaconda and the spark invokes it automatically.