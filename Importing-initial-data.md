Once you've got Tabbycat [[installed|Installing locally]], the next step is to import data for the tournament. The initial import requires details of all institutions, teams, speakers and adjudicators, and specifications for how many rounds and their properties. We don't currently have a way of doing this from the web interface. There are a few ways to do it.

**Technical note.** With any method, the objective is to create one `Tournament` object, and `Round`, `Venue`, `Institution`, `Team`, `Speaker`, `Adjudicator`, `AdjudicatorConflict` and `AdjudicatorInstitutionConflict` objects for each round, venue, and so on.

## Manual setup
For sufficiently small tournaments, you might just choose to edit the database via the Django administrative interface.

**Caution!** The Django administrative interface is very powerful, and naturally if you mess things up, you can insert potentially catastrophic inconsistencies into the database. When you're setting up a tournament for the first time, this is highly unlikely to happen, but it's worth keeping in mind.

1. Open up your the admin area of your site by going to the URL with /admin/ on the end, _e.g._ if your URL root is 127.0.0.1:8000, then [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/).
2. Then click **Debate** in the sidebar.
3. Create a new Tournament object, and input all of its rounds
4. Create the Venues
5. Create the Institutions
6. Create the Teams, and input their speakers
7. Create the Adjudicators, and input their conflicts

## The `import_tournament` command

We've written a management command called `import_tournament` to help automate the tournament set-up. The script, however, is neither foolproof nor comprehensive, so you might find you need to modify things slightly if your tournament structure is different from ours. Be prepared to try this a few times to get it to work. Nonetheless, this is probably the fastest way to set up a tournament.

1. Copy and rename the ```data/dummy``` folder
2. See the CSV files in the new folder, and add/replace the data as per your tournament. Note that the institutions (*i.e.* first column) in the ```speakers.csv``` and ```adjudicators.csv``` files must match the institutions in the second columnof the ```institutions.csv``` file. And that all CSV files must end with a blank line.
3. Use this command, replacing 'dummy' with your new folder's name and '7' with the number of rounds in your tournament:

        $ ./manage.py import_tournament dummy 7 no

4. Assuming the command completes successfully without errors, you should double check the data in the Django interface, as described above in *Manual setup.* In particular you should check that the *Rounds* have the correct draw types and that silent rounds have been marked correctly.

### Using `import_tournament` on a Heroku setup

At present the `import_tournament` script does not work on Heroku. For now, if you want to automate the import process, do as follows:

1. Install Tabbycat locally (if you haven't already). Note: this folder's name is used for URLS; it should only contain lower case letters along with _'s and -'s (do not use spaces).

2. Use the `import_tournament` command, as above.

3. Deploy to Heroku as per [[Installing on Heroku]], but skip running the lines with `manage.py` in them.

4. Find the name of your Heroku database (it will look something like `HEROKU_POSTGRESQL_NAVY_URL`) using:

        $ heroku pg:psql

5. Use [`pg:push`](https://devcenter.heroku.com/articles/heroku-postgresql#pg-push) to copy your local database to Heroku.

        $ heroku pg:push YOUR_LOCAL_DATABASE_NAME YOUR_HEROKU_DATABASE_NAME --app YOUR_APP_NAME

    * `YOUR_LOCAL_DATABASE_NAME` is the name of your local database.
    * `YOUR_HEROKU_DATABASE_NAME` is the name of the Heroku database you just found in step 4.
    * `YOUR_APP_NAME` is the subdomain of your app at its Heroku URL.

    You might need to add `PGUSER=username` to the beginning of the line (`PGUSER=username heroku...`) if the Postgres owner of the database isn't your normal account.

## Writing your own script

If you find the `import_tournament` script requires too much modification, you might write your own script. You could follow _[import_tournament.py](https://github.com/czlee/tabbycat/blob/master/debate/management/commands/import_tournament.py)_ as an example, or there are also examples elsewhere in the _data_ directory.

If you add yours to _debate/management/commands_, then it must follow [Django's guidelines for custom management commands](https://docs.djangoproject.com/en/dev/howto/custom-management-commands/) and is run using `./manage.py`. If you add yours to the _data_ directory, then you just run it using `python`.

If you're familiar with Python and Django, this is less work than it sounds like, mainly because you don't have to foolproof the scripts so can code fast and loose. We recommend importing from CSV files and using Python's [csv module](https://docs.python.org/2/library/csv.html). But there is something of a learning curve—for example, you'll naturally have to familiarize yourself with the models in _[debate/models.py](https://github.com/czlee/tabbycat/blob/master/debate/models.py)_ to do this.