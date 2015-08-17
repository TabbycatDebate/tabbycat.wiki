## What is a local install and should I use one?

Tabbycat is a web-based system: it's designed to run as a web site. However, instead of installing it on a web server, you can get your computer to act like a web server, serving web pages to yourself.

You should use a local install if:
* you're trying out the software for the first time
* you're involved in developing Tabbycat
* you won't have access to the internet at your tournament, or internet access will be flaky
* your tournament is small and doesn't require a public interface

If you want to run Tabbycat on an internet-accessible site, have a look at [[Installing on Heroku]].

## Requisite technical knowledge
You need at least a passing familiarity with command-line interfaces to do this comfortably. We'll talk you through the rest.

This page lists instructions for **Linux** and **OS X**. Chuan-Zheng's figured out how to do it on Windows, and is in the process of writing up instructions.

## Dependencies

In order to use Tabbycat, you must have Python 2.7, pip, virtualenv, Git and PostgresQL already installed on your machine. See the following for install instructions:

* [How to set up Git](https://help.github.com/articles/set-up-git) (all platforms)
* [How to install Python, pip, and virtualenv on Linux](http://docs.python-guide.org/en/latest/starting/install/linux/)
* [How to install Python, pip, and virtualenv on OS X](http://docs.python-guide.org/en/latest/starting/install/osx/)
* [How to setup PostgreSQL on Linux](http://www.postgresql.org/download/macosx/)
* [How to setup PostgreSQL on OS X](http://marcinkubala.wordpress.com/2013/11/11/postgresql-on-os-x-mavericks/)

<table><tr><td><strong>Note:</strong> Tabbycat requires Python 2.7, not 2.6 or any 3.x. We don't currently have plans to migrate to Python 3.</td></tr></table>

## Installing
1. Install the dependencies above.

2. Clone the repository:

        $ git clone https://github.com/czlee/tabbycat.git

3. Create a virtualenv in the project's root directory:

        $ virtualenv venv

4. Activate the virtualenv. Note that you'll need to activate the venv this way **each time** you want to run the project.

        $ source venv/bin/activate

5. Upgrade to the latest version of the pip installer:

        $ pip install --upgrade pip

6. Install the project's requirements. Note this requires an internet connection and can take some time:

        $ pip install -r requirements_common.txt

   *Known issues with requirements installation:*

    1. If on OS X 10.9+ or using XCode 5.1+, installing `psycopg2` may fail. In that case, run the following:

            $ ARCHFLAGS=-Wno-error=unused-command-line-argument-hard-error-in-future pip install -r requirements_common.txt

7. If you like, you can do steps 7 and 8 in a new shell while the installation in step 6 is in progress.

   If you haven't already got one, create a blank database.

        $ createdb YOUR_DATABASE_NAME

   (If you've created a separate PostgresQL account for the database, you might precede this with `PGUSER=<username>` or use `-U <username>` option.)

8. Copy ```local_settings.example``` to ```local_settings.py``` and edit the settings in the `DATABASES` dictionary to match your database setup and the details of your blank database.  You most likely need to set `'NAME'`, `'USER'` and `'PASSWORD'`, to `YOUR_DATABASE_NAME`, your PostgresQL username and password respectively.

9. Sync and migrate the database:

        $ dj makemigrations debate
        $ dj migrate
        $ dj createsuperuser

   It's okay if the last line fails because something "already exists".

10. Start the local server using:

        $ dj runserver

11. Open the site up by visiting [127.0.0.1:8000](http://127.0.0.1:8000/)

Naturally, your database is probably currently empty, so proceed to [[importing initial data]].

### Starting up the server the next time
To resume running the server at a later date, change to the Tabbycat directory and repeat steps 3 and 10, that is:

        $ cd [wherever your tabbycat directory is]/tabbycat
        $ source venv/bin/activate
        $ dj runserver