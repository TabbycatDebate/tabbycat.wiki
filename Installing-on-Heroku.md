

## Add-ons
At a minimum, we expect you to have the following add-ons, which are all (as of July 2014) free:
* [Heroku Postgres](https://devcenter.heroku.com/articles/heroku-postgres-plans): Hobby-basic
* [Memcachier](https://addons.heroku.com/memcachier): Developer
* [New Relic](https://addons.heroku.com/newrelic): Stark
* [PG Backups](https://addons.heroku.com/pgbackups): Plus

Strictly speaking, you don't *need* the last three for the system to work. Memcachier is the cache for the public interface, New Relic is a monitoring add-on, and PG Backups backs up the database. If you don't want to use the cache or monitoring, you'll need to change the source code so that it doesn't expect them. But they're free, so we recommend doing so.

For Australs 2014, we found that the `hobby-basic` plan of Heroku Postgres didn't allow enough rows, so we upgraded to `hobby-dev`, which was enough (and costs a few dollars). At the end of the tournament, we had about 20,000 rows. For similar-sized tournaments, you'll probably find about the same. If you're not sure, you can always start at `hobby-basic`&mdash;just be prepared to upgrade during the tournament if you run close to capacity.