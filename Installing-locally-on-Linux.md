Before you start, be sure to read our general information on [[local installations]] to help you understand what's going on.

## Requisite technical knowledge

You need to be familiar with command-line interfaces to get through this comfortably. While a background in the specific tools (Python, *etc.*) we use will make things easier for you, it's not necessary: we'll talk you through the rest.

<table><tr><td><i>Advanced users: Tabbycat is a Django project, so can be installed in any manner that Django projects can normally be installed. For example, if you prefer some SQL system other than PostgreSQL, you can use it so long as it's Django-compatible. Just be aware that we might not have tried it.</i></td></tr></table>

## 1. Install dependencies
First, you need to install all of the software on which Tabbycat depends, if you don't already have it installed.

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

## 2. Get the source code

There are two ways to get the source code: by using Git, or by downloading a release zip file. We encourage you to use Git. It'll be easier to keep up to date with Tabbycat and to deploy to a Heroku installation later. However, Git can be confusing for first-timers, so if you just want to get going, the tar.gz file will do fine.

### Option 1: Clone the Git repository
``` bash
$ git clone https://github.com/czlee/tabbycat.git
```

<table><tr><td><i>If you have a GitHub account, you might like to fork the repository first, to give yourself a little more freedom.</i></td></tr></table>

### Option 2: Download a release package
1. [**Follow this link** to see our latest release is](https://github.com/czlee/tabbycat/releases).
2. Replacing `0.7.1` with whatever the latest version number is (not code name):

   ``` bash
   $ wget https://github.com/czlee/tabbycat/archive/v0.7.1.tar.gz
   $ tar xf v0.7.1.tar.gz
   $ cd tabbycat-0.7.1
   ```

## 3. Set up a new database
<table><tr><td>You can skip step 1 if this is not your first installation. Every Tabbycat installation requires its own database, but they can use the same login role if you like.</td></tr></table>

1. Create a new user account with create database privileges, replacing `myusername` with whatever name you prefer. If you don't know what username to pick, use `tabbycat`.
   ``` bash
   sudo -u postgres createuser myusername --createdb
   ```

2. 

## 4. Install Tabbycat