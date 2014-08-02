Once you've got Tabbycat installed, the next step is to import data for the tournament. We don't currently have a way of doing this from the web interface. There are a few ways to do it.

**Technical note.** With any method, the objective is to create one `Tournament` object, and `Round`, `Venue`, `Institution`, `Team`, `Speaker`, `Adjudicator`, `AdjudicatorConflict` and `AdjudicatorInstitutionConflict` objects for each round, venue, and so on.

## Manual setup
For sufficiently small tournaments, you might just choose to edit the database via the Django administrative interface.

**Caution!** The Django administrative interface is very powerful, and naturally if you mess things up, you can insert potentially catastrophic inconsistencies into the database. When you're setting up a tournament for the first time, this is highly unlikely to happen, but it's worth keeping in mind.

1. Open up your the admin area of your site by going to the URL with /admin/ on the end, _e.g._ if your URL root is 0.0.0.0:5000, then [http://0.0.0.0:5000/admin/](http://0.0.0.0:5000/admin/).
2. Then click **Debate** in the sidebar.
3. Create a new Tournament object, and input all of its rounds
4. Create the Venues
5. Create the Institutions
6. Create the Teams, and input their speakers
7. Create the Adjudicators, and input their conflicts

## The `import_tournament` command

1. Copy and rename the ```data/dummy``` folder
2. See the CSV files in the new folder, and add/replace the data as per your tournament. Note that the institutions (*i.e.* first column) in the ```speakers.csv``` and ```adjudicators.csv``` files must match the institutions in the second columnof the ```institutions.csv``` file. And that all CSV files must end with a blank line.
3. Use this command, replacing 'dummy' with your new folder's name:

        $ ./manage.py import_tournament dummy

## Importing to a Heroku setup

At present the ```import_tournament``` script does not work on Heroku. For now, if you want to automate the import process, do as follows:

1. Install Tabbycat locally (if you haven't already).

2. Use the `import_tournament` command, as above.

3. Deploy to heroku as per **Deploy to Heroku**, but skip running the lines with ```manage.py``` in them

4. Find the name of your heroku database (it will look something like ```HEROKU_POSTGRESQL_NAVY_URL```) using:

        $ heroku pg:psql

5. Use [```pg:push```](https://devcenter.heroku.com/articles/heroku-postgresql#pg-push) to copy your local database to Heroku. Note that your ```APP_NAME``` is the subdomain of your app at its heroku url.

        $ heroku pg:push LOCAL_DATABASE_NAME HEROKU_DATABASE_NAME --app APP_NAME

    You might need to add `PGUSER=username` to the beginning of the line (`PGUSER=username heroku...`) if the Postgres owner of the database isn't your normal account.
