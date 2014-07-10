Once you've got Tabbycat installed, the next step is to import data for the tournament. We don't currently have a way of doing this from the web interface. There are a few ways to do it.

**Technical note.** With any method, the objective is to create one `Tournament` object, and `Round`, `Venue`, `Institution`, `Team`, `Speaker`, `Adjudicator`, `AdjudicatorConflict` and `AdjudicatorInstitutionConflict` objects for each round, venue, *etc.*.

### Using the Django administrative interface
For sufficiently small tournaments, you might just choose to edit the database via the Django administrative interface.

1. Open up your the admin area of your site by going to the local/heroku URL with /admin/ on the end, ie [*http://0.0.0.0:5000/admin/*](http://0.0.0.0:5000/admin/).
2. Then click **Debate** in the sidebar.
3. Create a new Tournament object, and input all of its rounds
4. Create the Venues
5. Create the Institutions
6. Create the Teams, and input their speakers
7. Create the Adjudicators, and input their conflicts

### Using the `import_tournament` command to import from CSV files

1. Copy and rename the ```data/dummy``` folder
2. See the csv files in the new folder, and add/replace the data as per your tournament. Note that the institutions (ie first row) in the ```speakers.csv``` and ```adjudicators.csv``` files must match the institutions in the second row of the ```institutions.csv``` file. And that all csv files must end with a blank line.
3. Use this command, replacing 'dummy' with your new folder's name:

        $ ./manage.py import_tournament dummy

### Importing from CSV files to a Heroku setup

At present the ```import_tournament``` script does not work on Heroku. For now, if you want to automate the import process, do as follows:

1. Import and setup your tournament as per **Setting up a Tournament Automatically (On a Local Install)**

2. Deploy to heroku as per **Deploy to Heroku**, but skip running the lines with ```manage.py``` in them

3. Find the name of your heroku database (it will look something like ```HEROKU_POSTGRESQL_NAVY_URL```) using:

        $ heroku pg:psql

3. Use [```pg:push```](https://devcenter.heroku.com/articles/heroku-postgresql#pg-push) to copy your local database to Heroku. Note that your ```APP_NAME``` is the subdomain of your app at its heroku url.

        $ heroku pg:push LOCAL_DATABASE_NAME HEROKU_DATABASE_NAME --app APP_NAME

    You might need to add `PGUSER=username` to the beginning of the line (`PGUSER=username heroku...`) if the postgres owner of the database isn't your normal account.
