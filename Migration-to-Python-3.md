The first pre-release of the Statisitcal Flood Estimation Tool was built using wxpython[1] and pyinstaller[2] among other libraries.  To make use of the floodestiamtion library created by faph it needs to be updated to Python 3.  Unfortunately wxpython and pyinstaller are both not yet migrated to 3.x.  It is hoped that cx_Freeze[3] can be used to replace pyinstaller for the freezing process and tkinker[4] can be used to replace wxpython.


1. http://wxpython.org/
2. http://www.pyinstaller.org/
3. http://cx-freeze.sourceforge.net/ 
4. https://wiki.python.org/moin/TkInter