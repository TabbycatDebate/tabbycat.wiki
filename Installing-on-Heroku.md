When running Tabbycat on the internet, we set it up on [Heroku](http://www.heroku.com/). The project is set up to be good to go on Heroku, and it works well for us, so if you'd like to run it online, we recommend that you do the same. Naturally, this requires you to have a Heroku account.

You need to have at least a passing familiarity with command-line interfaces to get through this. We'll talk you through the rest. We know this works on Linux and OS X. We haven't tried Windows, but in principle there should be a way.

If you're just trying Tabbycat out for the first time or don't need internet accessibility, you might consider [[installing locally]].

## Quick start
#### Forking the Git repository
You first need to clone the Git repository to your computer, using

    $ git clone https://github.com/czlee/tabbycat.git

But before you do that&mdash;Tabbycat is still in a development state, so you might find yourself making some tweaks to the source code. So it might be worth forking the repository on GitHub, and then cloning your forked repository instead.

#### Deploying to Heroku
Once you've got a local copy of the git repository, these commands can be used to deploy to Heroku, provided you have set up the [Heroku Toolbelt](https://devcenter.heroku.com/articles/getting-started-with-python#local-workstation-setup). Note that you don't need to [[install locally|Installing locally]] if you are just going to be running the tournament online.

If you need to use the `import_tournament` command to import initial data, skip the lines with `manage.py` in them. Have a look at [[Importing initial data#using-import_tournament-on-a-heroku-setup]] for instructions.

    $ heroku create
    $ heroku config:set HEROKU=1
    $ git push heroku master
    $ heroku ps:scale web=1
    $ heroku run python manage.py makemigrations debate
    $ heroku run python manage.py migrate
    $ heroku run python manage.py createsuperuser
    $ heroku addons:add memcachier
    $ heroku addons:add pgbackups
    $ heroku addons:add newrelic
    $ heroku config:set NEW_RELIC_APP_NAME='Tabby Cats'
    $ heroku open

## Add-ons
At a minimum, we expect you to have the following add-ons, which are all (as of July 2014) free:
* [Heroku Postgres](https://devcenter.heroku.com/articles/heroku-postgres-plans): Hobby-basic
* [Memcachier](https://addons.heroku.com/memcachier): Developer
* [New Relic](https://addons.heroku.com/newrelic): Stark
* [PG Backups](https://addons.heroku.com/pgbackups): Plus

Strictly speaking, you don't *need* the last three for the system to work. Memcachier is the cache for the public interface, New Relic is a monitoring add-on, and PG Backups backs up the database. If you don't want to use the cache or monitoring, you'll need to change the source code so that it doesn't expect them. But they're free, so we recommend doing so.

For Australs 2014, we found that the `hobby-basic` plan of Heroku Postgres didn't allow enough rows, so we upgraded to `hobby-dev`, which was enough (and costs a few dollars). At the end of the tournament, we had about 20,000 rows. For similar-sized tournaments (84 teams, 8 prelim rounds), you'll probably find about the same. If you're not sure, you can always start at `hobby-basic`&mdash;just be prepared to [upgrade](https://devcenter.heroku.com/articles/upgrade-heroku-postgres-with-pgbackups) during the tournament if you run close to capacity.

## Custom domain name
Your Heroku app will be at yourappname.herokuapp.com. You probably want it to be a subdomain of your tournament's website, like tab.australs2014.com or something like that. Instructions for this are [in the Heroku documentation](https://devcenter.heroku.com/articles/custom-domains). Basically there are two things to do:

1. Add a DNS entry to your website, with record `CNAME`, name `tab` (or whatever you prefer) and target `yourappname.herokuapp.com`. You'll need to figure out how to do this with your tournament website hosting service (which is probably not Heroku).

2. Add a custom subdomain to Heroku, like this:

        $ heroku domains:add tab.yourwebsite.com