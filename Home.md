Since there's other people starting to contribute code, I guess I need to explain some of the code structure so people can figure it out.

The election report system was originally set up using Contact Form 7 and [Contact Form 7 DB](https://cfdbplugin.com/) plugins for WordPress, and originally did nothing but insert the form responses into the database.  It's been iteratively improved on since then, but the base forms are still using CF7DB (mainly because nobody's had time to re-implement the form submission as a standalone thing within this plugin).  This makes acting on data in the database a little bit funky because of [the way CF7DB stores the form submissions](https://cfdbplugin.com/?page_id=71).

To that end, we have a few MySQL Views defined which pivot the form submissions table on the fields for specific forms, to make them behave more like you'd expect them to.  The catch is that the views are, of course, read-only, so if you have to do anything that writes....  good luck :-)  (it's not impossible, it'll just require some thought).

I've used a lot of JavaScript to make up for some of the deficiencies in the forms plugin (such as making multi-part forms for election submission that count the number of times you submitted based on the number of candidates you said you had, making a unit selector widget that picks from a list, etc).

One other issue of note is that because we're still using the CF7 forms, a lot of the JavaScript is dependent on things defined in the forms, which have to be edited in the admin area in the WordPress GUI. So any coding that requires modifications to the forms themselves will need to be coordinated with some manual editing in the UI when you deploy. (Unless you re-implement the entire forms in the plugin, which would require adding more DB tables to store them in)

### What's where in the database

Name | Type | Purpose
-----|------|---------
wp_oa_chapters | table | manually created list of chapters in the lodge
wp_oa_districts | table | manually created list of districts in the lodge
wp_oa_units | table | list of units in the lodge. This is populated by the unit upload in WP Admin.
wp_oa_ue_schedules | view | pivot table of the unit election requests form submissions
wp_oa_ue_units | view | pivot table of the unit data from unit election report form submissions
wp_oa_ue_candidates | view | pivot table of the scout data from unit election report form submissions
wp_oa_ue_adults | view | pivot table of the adult nominations form submissions
wp_oa_ue_candidates_merged | table | processed scout candidates, prepped for export
wp_oa_ue_adult_nominations | table | processed adult nominations, prepped for export

### What's where in the code

Filename | Purpose
---------|---------
ballot.php | the code behind the ballot generator. Executed directly by the ballot generator form, runs outside of the WordPress context (generates a PDF and exits)
nslodge-custom.php | The main plugin loaded by WordPress. It mainly just includes everything else.
includes/ajax-calls.php | This contains the autocomplete code for the troop selector widget, and also does the javascript injection for the pages that need javascript.
includes/election-calendar-utils.php | A bunch of utility functions for interacting with the calendar. This is a bridge between this plugin and the Google Calendar plugin.
includes/ballot-generator-form.php | The ballot generator form.
includes/management-options-page.php | The admin page in WP Admin. Currently the only thing here is the unit list upload.
includes/approve-adults.php | View and approve adult nominations.
includes/merge-candidates.php | View and approve unit election reports. It's called "merge" because multiple reports can get filed and you pick which versions to keep for the final election report.
includes/election-dashboard.php | The code behind most of the stuff that lives under the /ue/dashboard URL (the graphs and chapter pages)
js/report-scout.js | JS injected into the scout information page in the unit election report form
js/report-unit.js | JS injected into the unit information page in the unit election report form
js/ballot.js | JS injected into the ballot generator page
js/unit-picker.js | This is the generic version of the unit picker widget. Pages that use it and don't do complicated things with it just load this.
js/chapter-meetings.js | JS injected into the chapter meetings page on the website. Operates the chapter-selector for displaying meeting times.
js/report-complete.js | JS injected into the "thanks for submitting" page after filing a unit election report. Its main purpose is to do the calculations to tell them how many adult candidates they're allowed.
js/adult-nomination.js | JS injected into the adult nomination form
css/chart-colors.css | define the colors for the pretty graphs here (used site-wide)
css/wp-admin.css | This is only invoked on the dev site - makes the admin menus hot pink so you know you're on the dev site.
css/wp-devmain.css | This is only invoked on the dev site - makes the side borders hot pink so you know you're on the dev site.
css/autocomplete.css | used by the unit picker widget to style the autocomplete drop-down.
css/wp-overrides.css | This is the primary CSS file for the site as a whole - if you want to change something anywhere on the site not covered by the above, put it here.

