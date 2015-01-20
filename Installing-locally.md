You should use a local install for
* trying out the software for the first time,
* development, and
* if you like, running a small-scale, non-high-risk operation without a public interface.

You need at least a passing familiarity with command-line interfaces to do this comfortably. We'll talk you through the rest.

We know that this works on Linux and OS X. We haven't tried Windows, though in principle there should be a way, possibly just not the same as the instructions we give below.

If you want to run Tabbycat on an internet-accessible site, have a look at [[Installing on Heroku]].

## Dependencies

The project depends on having Python 2.7, pip, virtualenv, Git, PostgreSQL, and a blank PostgreSQL database setup on your local machine. See the following for install instructions:

* [How to setup Git](https://help.github.com/articles/set-up-git)
* [How to install Python, pip, and virtualenv on Linux](http://docs.python-guide.org/en/latest/starting/install/linux/)
* [How to install Python, pip, and virtualenv on OS X](http://docs.python-guide.org/en/latest/starting/install/osx/)
* [How to setup PostgreSQL on Linux](https://wiki.postgresql.org/wiki/Detailed_installation_guides#Any_UNIX-Like_Platform)
* [How to setup PostgreSQL on OS X](http://marcinkubala.wordpress.com/2013/11/11/postgresql-on-os-x-mavericks/)

<table><tr><td><strong>Note:</strong> Tabbycat requires Python 2.7, not 2.6 or any 3.x. We don't currently have plans to migrate to Python 3.</td></tr></table>

## Installing
1. Install the dependencies above.

2. Clone the repository:

        $ git clone https://github.com/czlee/tabbycat.git

2. Create a virtualenv in the project's root directory:

        $ virtualenv venv

3. Activate the virtualenv. Note that you'll need to activate the venv this way **each time** you want to run the project.

        $ source venv/bin/activate

3. Install the project's requirements. Note this requires an internet connection and can take some time:

        $ pip install -r requirements.txt

   *Known issues with requirements installation:*

    1. If on OS X 10.9+ or using XCode 5.1+, installing `psycopg2` may fail. In that case, run the following:

            $ ARCHFLAGS=-Wno-error=unused-command-line-argument-hard-error-in-future pip install -r requirements.txt

    2. Installing `pylibmc` might fail on **Linux**. There are a few dependencies, which (to our knowledge) include `python-dev` and `libmemcached-dev` on. You should try installing these using (just the ones you need):

            $ sudo apt-get install python-dev libmemcached-dev

       and try again. (See [issue #33](https://github.com/czlee/tabbycat/issues/33) for more details.)
    
    3. Installing `pylibmc` might also fail on **OS X**. You should install [homebrew](http://brew.sh) and try installing:

            $ brew install libmemcached

       and try again. (See [issue #33](https://github.com/czlee/tabbycat/issues/33) for more details.)

5. If you haven't already got one, create a blank database.

        $ createdb YOUR_DATABASE_NAME

   (If you've created a separate PostgresQL account for the database, you might precede this with `PGUSER=...`.)

6. Copy ```local_settings.example``` to ```local_settings.py``` and edit the settings in the `DATABASES` dictionary to match your database setup and the details of your blank database.  You most likely need to set `'NAME'`, `'USER'` and `'PASSWORD'`, to `YOUR_DATABASE_NAME`, your PostgresQL username and password respectively.

7. Sync and migrate the database:

        $ python manage.py syncdb
        $ python manage.py schemamigration debate --initial
        $ python manage.py migrate debate

   It's okay if the last line fails because something "already exists".

8. Start the local server using:

        $ foreman start

9. Open the site up by visiting [http://0.0.0.0:5000/](http://0.0.0.0:5000/)

Note that to resume running the server at a later date, you will need change to the project's directory and repeat **step 3** and **step 9** each time.

Naturally, your database is probably currently empty, so proceed to [[importing initial data]].