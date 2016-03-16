I'm using a Mac. The python that comes with the Mac is of little/no use if you want to install additional packages like numpy, scipy, pandas, ipython. I always had trouble installing these packages. Hence I go with `homebrew` python.

In the terminal
If you do not have homebrew install, install it first  
`$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`  

Then install python  
`$ homebrew python`  

This will install a new copy of python. Usually this install should automatically change your python home to newly installed python. Check it by   
`$ which python`   
that should return  
`/usr/local/bin/python`  

###Installing numpy, scipy, pandas, ipython
For me, homebrew packages took too long to install these packages, hence I used `pip`. If you do not have `pip`, install it.  

`$ sudo easy_install pip`  

`$ pip install numpy`  
`$ pip install scipy`  
`$ pip install pandas`  
`$ pip install matplotlib`  
`$ pip install jupyter`    

Enjoy Python and data frames!!
