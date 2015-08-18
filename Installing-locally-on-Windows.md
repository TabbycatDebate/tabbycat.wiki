Before you start, be sure to read our general information on [[local installations]] to help you understand what's going on.

## Requisite technical knowledge

You need to be familiar with command-line interfaces to get through this comfortably. While a background in the specific tools (Python, *etc.*) we use will make things easier for you, it's not necessary: we'll talk you through the rest. You just need to be prepared to bear with us.

In these instructions, we'll use Windows PowerShell, which comes with every installation of Windows (since XP). The easiest way to find it (on Windows 7 and later) is to search for it in your Start Menu.

## Installing dependencies
First, you need to install all of the software on which Tabbycat depends.

### Git
[**Follow this link**, and install GitHub for Windows](https://help.github.com/articles/set-up-git/).

### Python
[**Follow this link**, and download and install Python 2.7](https://www.python.org/downloads/release/python-2710/). Take note of the following:
* Which link should I click?
    * If you have 32-bit Windows, choose the "Windows x86 MSI installer".
    * If you have 64-bit Windows (and not an Itanium processor), you can choose either of the two MSI installers, but it's better to choose the "Windows x86-64 MSI installer".
    * If you're not sure whether you have 32-bit or 64-bit Windows, consult "About your PC" or "System Properties" in your Start Menu.
* Your installation path must not have spaces in it. The default install directory is `C:\Python27`; we recommend that you keep it there.
* **Important! When you get to the Customize screen, change "Add python.exe to Path" to "Will be installed on local hard drive"**, as shown below:

![Python: Adding python.exe to Path](https://raw.githubusercontent.com/wiki/czlee/tabbycat/images/installation/python-windows-path.png)

To check that Python is installed correctly, open Windows PowerShell, type "`python`" and press Enter. It should look something like this. If you installed the 32-bit version, it will say "`32 bit`" instead of "`64 bit`".

![PowerShell window with Python installed](https://raw.githubusercontent.com/wiki/czlee/tabbycat/images/installation/python-windows-installed.png)

**If you already have Python**, great! There are some things you should double-check about your installation:
* You must have Python 2.7. No other versions of Python are supported.
* Your installation directory must not have any spaces in it. The default install directory is `C:\Python27`, so yours is probably there. But it's not allowed to be in, for example, `C:\Program Files\Python27`.
* The following must be part of your `PATH` environment variable: `C:\Python27;C:\Python27\Scripts`.

### Setuptools, Pip and Virtualenv


### PostgresQL