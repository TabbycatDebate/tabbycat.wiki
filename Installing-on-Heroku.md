When running Tabbycat on the internet, we set it up on [Heroku](http://www.heroku.com/). The project is set up to be good to go on Heroku, and it works well for us, so if you'd like to run it online, we recommend that you do the same. Naturally, this requires you to have a Heroku account.

You need to have at least a passing familiarity with command-line interfaces to get through this. We'll talk you through the rest.

If you're just trying Tabbycat out for the first time or don't need internet accessibility, you might consider [[installing locally]].

## Installation instructions
This isn't necessarily the only way to install Tabbycat, it's just a way that we know works. (If you're familiar with Heroku and Git, then we trust you'll know what you're doing.) We've tested it successfully on Windows, Linux and Mac OS.

<table><tr><td>You don't need to [[install locally|Installing locally]] if you are just going to be running the tournament online.</td></tr></table>

#### 1. Install Heroku Toolbelt
If you don't already have it, go to https://toolbelt.heroku.com/ and install Heroku Toolbelt.

(To our knowledge, there's no way to install Tabbycat without Heroku Toolbelt, because you need it in order to initialize the database.)

#### 2. Clone the Git repository.
You first need to clone the Git repository to your computer. Open **Command Prompt** (Windows) or **Terminal** (Linux, Mac OS). Navigate to an appropriate directory on your computer using `cd` (creating directories using `mkdir` as appropriate), then run this command (without the `$` sign):

    $ git clone https://github.com/czlee/tabbycat.git

Then navigate to your new directory:

    $ cd tabbycat

<table><tr><td>If this is your second time creating a Tabbycat instance on Heroku from this computer, you don't need to clone the repository a second time. Just run <code>git pull</code> to update the code to the latest version, and press ahead to step 3: Deploy to Heroku.</td></tr></table>

#### 3. Deploy to Heroku.
Now, run the following commands (without the `$` signs), except:
* If you need to use the `import_tournament` command to import initial data, skip the lines with `manage.py` in them. Have a look at [[Importing initial data#using-import_tournament-on-a-heroku-setup]] for instructions.
* If you want to specify the Heroku URL of your website, instead of the first line, use `heroku create yourtournamenturl`, and your website will be at *yourtournamenturl.herokuapp.com*.

```
    $ heroku create
    $ heroku addons:create memcachier
    $ heroku config:add WAITRESS_THREADS=4 DEBUG=0
    $ git push heroku master
    $ heroku run python manage.py migrate auth
    $ heroku run python manage.py migrate
    $ heroku run python manage.py makemigrations debate
    $ heroku run python manage.py migrate
    $ heroku run python manage.py createsuperuser
    $ heroku open
```

## Addons

For Australs 2014, we found that the `hobby-basic` plan of Heroku Postgres didn't allow enough rows, so we upgraded to `hobby-dev`, which was enough (and costs a few dollars). At the end of the tournament, we had about 20,000 rows. For similar-sized tournaments (84 teams, 8 prelim rounds), you'll probably find about the same. If you're not sure, you can always start at `hobby-basic`&mdash;just be prepared to [upgrade](https://devcenter.heroku.com/articles/upgrade-heroku-postgres-with-pgbackups) during the tournament if you run close to capacity.

## Custom domain name

Your Heroku app will be at yourappname.herokuapp.com. You probably want it to be a subdomain of your tournament's website, like tab.australs2014.com or something like that. Instructions for this are [in the Heroku documentation](https://devcenter.heroku.com/articles/custom-domains). Basically there are two things to do:

1. Add a DNS entry to your website, with record `CNAME`, name `tab` (or whatever you prefer) and target `yourappname.herokuapp.com`. You'll need to figure out how to do this with your tournament website hosting service (which is probably not Heroku).

2. Add a custom subdomain to Heroku, like this:

        $ heroku domains:add tab.yourwebsite.com