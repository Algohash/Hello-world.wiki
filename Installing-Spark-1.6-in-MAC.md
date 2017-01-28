### Download and install [Oracle Java SE JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)
```
java -version
java version "1.8.0_121"
Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode
```

### Install [Anaconda](https://www.continuum.io/downloads). 
Anaconda is a python package manager. It is a package bundle that maintains all the necessary packages in one place. It is easy to update and change packages within Anaconda.
Set the environment variables pointing to the Anaconda python rather than the MAC default python.
```
export ANACONDA_ROOT=/Users/harisankarnamasivayam/Systems/anaconda 
export PATH="$ANACONDA_ROOT/bin:$PATH"
```
Once this is done typing `python` in terminal should return something like this
```
>>>python
`Python 3.5.2 |Anaconda 4.2.0 (x86_64)| (default, Jul  2 2016, 17:52:12) 
[GCC 4.2.1 Compatible Apple LLVM 4.2 (clang-425.0.28)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
```
