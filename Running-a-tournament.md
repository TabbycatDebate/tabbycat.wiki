Once you've got all the [[data imported|Setting up a tournament]], you're ready to go! This page outlines what you would do during the tournament.

## At the start of the tournament

### Last steps in configuration
1. After importing all your data, log into the site as an admin, and go to the tournament configuration page by clicking **Config** at the top. Adjust the speaker ranges and interface options to your liking.
2. Go to the /admin/ area to add any users that should have access to data-entry functions, but not the main tab backend. See [[User accounts and interfaces#adding accounts]] for information on how to do this.
    <table><tr><td><em>Note:</em> The people you're adding accounts for should be physically present when you do this, so that they can enter their password.</td></tr></table>

### In the briefing

If you're using the online submissions feature, some things you should probably mention in the briefing:

* Adjudicators must fill out ballots completely, including motions and venues - they are entered into the system.
* There is a static URL for each person's ballots and feedback forms. It can be bookmarked, or the page can refreshed after each round.
* If people submit a result or feedback online, they should indicate that they have done so on the paper copy of their ballot.

## Running a round
The menu is at the top of the page. In the admin interface, tournament-wide pages and frequently-used round-specific pages for the current round are on the left. Round-specific pages for all rounds are on the right.

![Tabbycat admin menu](https://raw.githubusercontent.com/wiki/czlee/tabbycat/images/tabbycat-admin-menu.PNG)

### Generating the draw
This is all done from an admin interface (*i.e.*, by the tab director or adjudication core member).

1. **Set availability.** For each round, you need to set the venue, team and adjudicator availability. To do this, click the round on the right of the menu, then click **Venue Checkins**, **Adj Checkins** and **Team Checkins** in turn. On each page, edit the availability and click **Save changes**.
    <table><tr><td> <em>Note:</em> You don't need to do Participant Checkins. That feature doesn't factor into the draw. It was implemented to replace the roll call with barcode scanning, which you may or may not like to use.</td></tr></table>

2. **Generate the draw.** Go to the **Draw** page (at the top-left of the page). Follow the instructions to generate the draw.
    <table><tr><td> <p><em>Note:</em> Tabbycat will show you a draft draw before you confirm it. In the draft draw, it'll show you details so that you can understand how it came up with the draw, pointing out pull-ups and conflict swaps and the like. This is for you to double-check. While there are some basic tests on the draw algorithm, it never hurts to sanity-check it again. But you can't actually modify the draw from the user interface, and we've never needed to. </p>

        <div>If you <em>do</em> find something wrong with a draft draw, the only remedy is to edit the database directly. Needless to say, you should be very careful about doing this (and make a backup before trying).</div></td></tr></table>

3. **Allocate adjudicators.** Click **Edit adjudicators** and allocate adjudicators. It's a good idea to save periodically, in case something goes wrong or you want to revert.

4. **Release to public.** If you're using the public draw function, use the **Release to Public** button to publicly display the draw page.

5. **Enter motions.** Enter the motion(s) for each round on the Motions page.
    <table></tr><td><em>Note:</em> Currently, this is mandatory. We eventually intend to make it optional, but this is low priority. If you'd like it to be optional, please get in touch with us and we'll accord it higher priority.</td></tr></table>

### Entering results
See [[Data entry]] for more details about this process.

6. Enter debate results and feedback as they come in (and/or allow online entry of results and feedback).
7. Both results and feedback entered in the tab room or online need to be confirmed before the results are counted.

You can track data entry from the **Status** page in an admin account.

<table><tr><td><strong>Warning!</strong> For major tournaments, we don't recommend entering any data from an admin's account. This is because the admin interface (intentionally) does not enforce the data confirmation procedure.</table>

### Advancing the current round

Once you've got all the results entered and confirmed, you're ready to progress to the next round. There isn't currently a way to do this from the user interface. Do advance to the next round:

1. Go to the Django /admin/ area.
2. Next to *Tournaments*, click **Change**.
3. Click your tournament.
4. Change the *Current round* field.

<table><tr><td><p><strong>Warning!</strong> When you advance to the next round, if you've enabled public results, the results for the current round (which is now the previous round) will be release to the public <em>unless</em> the round is marked as "silent" in the database. So if you're careful about when results should be released, don't change the current round until you're ready to release those results.</p>

<div>There is a design assumption that you will always want to release results for non-silent rounds before you start working on the draw for the next round. If this isn't true for you, please get in touch with us so that we know. The workaround is to make all rounds silent, then unsilent them when you're ready to release results.</div></td></tr></table>

## Wrapping up

Tabs can be released using the *Tab released* option under configuration. Note that you probably want to turn off the *Public ballots*, *Public feedback*, *Feedback progress*, and *Public draw* options at this stage.
