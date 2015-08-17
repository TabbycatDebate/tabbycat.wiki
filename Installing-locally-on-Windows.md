Before you start, be sure to read our general information on [[local installations]] to help you understand what's going on.

## Requisite technical knowledge

You need to be familiar with command-line interfaces to get through this comfortably. While a background in the specific tools (Python, *etc.*) we use will make things easier for you, it's not necessary: we'll talk you through the rest. You just need to be prepared to bear with us.

In these instructions, we'll use Windows PowerShell, which comes with every installation of Windows (since XP). The easiest way to find it (on Windows 7 and later) is to search for it in your Start Menu.

## Installing dependencies
First, you need to install all of the software on which Tabbycat depends.

### Git
Follow the [instructions to install GitHub for Windows](https://help.github.com/articles/set-up-git/).

### Python
[Download and install Python 2.7.](https://www.python.org/downloads/release/python-2710/)
* If you have 32-bit Windows, choose the "Windows x86 MSI installer".
* If you have 64-bit Windows (and not an Itanium processor), you can choose either of the two MSI installers, but it's better to choose the "Windows x86-64 MSI installer".
* If you're not sure, consult "About your PC" or "System Properties" in your Start Menu.
* Remember which one you downloaded. It matters later.

**If you already have Python**, great! There are some things you should double-check about your installation:
* You must have Python 2.7. No other versions of Python are supported.
* Your installation directory must not have any spaces in it. The default install directory is `C:\Python27`, so yours is probably there. But it's not allowed to be in, for example, `C:\Program Files\Python 27`.
* The following must be part of your `PATH` environment variable: `C:\Python27;C:\Python27\Scripts`.

To check that Python is installed correctly, open a Windows PowerShell (look in your Start Menu, it comes with Windows), type "`python`" and press Enter. It should look something like this:
[screenshot]

### Setuptools, Pip and Virtualenv

### PostgresQL