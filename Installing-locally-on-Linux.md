Before you start, be sure to read our general information on [[local installations]] to help you understand what's going on.

## Requisite technical knowledge

You need to be familiar with command-line interfaces to get through this comfortably. While a background in the specific tools (Python, *etc.*) we use will make things easier for you, it's not necessary: we'll talk you through the rest.

<table><tr><td><i>Advanced users: Tabbycat is a Django project, so can be installed in any manner that Django projects can normally be installed. For example, if you prefer some SQL system other than PostgreSQL, you can use it so long as it's Django-compatible. Just be aware that we might not have tried it.</i></td></tr></table>

## 1. Install dependencies

<table><tr><td><strong>These instructions are for Ubuntu.</strong> If you have another distribution of Linux, we trust you'll know how to navigate the package manager for your distribution to install the dependencies.</td></tr></table>

### 1(a). Python
You probably already have Python installed. Check:
``` bash
$ python --version
Python 2.7.6
```
You must have Python 2.7 installed. For example, `2.7.6` and `2.7.10` are fine, but `2.6.9` and `3.4.3` are not. If you don't, run `sudo apt-get install python`, or [download Python 2.7.10 from the Python website](https://www.python.org/downloads/release/python-2710/).

### 1(b). Virtualenv
> *Virtualenv allows you to create separate, isolated virtual Python environments, each with their own packages installed.*

If you have pip installed, the [recommend way](https://virtualenv.pypa.io/en/latest/installation.html) is to use it to install virtualenv:
``` bash
$ pip install virtualenv
```

If you don't have pip, you can install it using `sudo apt-get install python-pip`, then run the above command. If you don't want pip, you can also install virtualenv using `sudo apt-get install python-virtualenv`.

### 1(c). PostgreSQL
> *PostgreSQL is a database management system.*

As per the [PostgreSQL installation instructions](http://www.postgresql.org/download/linux/ubuntu/),
``` bash
$ sudo apt-get install postgresql-9.4
```