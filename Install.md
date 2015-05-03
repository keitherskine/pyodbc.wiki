### Overview

Typically, pyodbc is installed like any other Python package by running:

`pip install pyodbc`

from a Windows DOS prompt or Unix shell.  See the pip [documentation](https://pip.pypa.io/en/latest/user_guide.html "pip user guide") for more details about the pip utility.

It is recommended that you consider using Python virtual environments before installing pyodbc.

When installing, you may find you get this error:
```
$ pip install pyodbc
Downloading/unpacking pyodbc
  Could not find any downloads that satisfy the requirement pyodbc
  Some externally hosted files were ignored (use --allow-external pyodbc to allow).
Cleaning up...
No distributions at all found for pyodbc
$
```
In which case, try:

`pip install pyodbc --allow-unverified pyodbc`

You will get some warning messages, but it should work.

#### Windows

Alternatively, pyodbc can be installed by downloading 'wheels' from Christoph Gohlke's excellent collection of Windows binaries, located [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyodbc "pyodbc wheels for Windows").

To install a wheel, simply download the appropriate one to your PC and run the following command from the DOS prompt:

`pip install C:\Path\To\Your\Downloaded\WheelFile.whl`
