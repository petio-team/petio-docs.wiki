# Frequently Asked Questions

* Is there a roadmap?
  * A public roadmap is planned

* Will you support Plex oAuth?
  * Plex oAuth is planned

* Some of my users are reporting they can't sign in
  * Do they use oAuth, such as Google or Facebook? That currently is not supported but support for it is planned.

* Why MongoDB?
  * We don’t use relational data so MongoDB in this instance is way faster for us to parse straight into the API worker.

* Can I request a single season?
  * We only support request for a complete series, although season requests are part of our roadmap.

* Does Petio scan my Plex libraries for existing content?
  * Yes, a partial scan is ran every 30 mins and a full scan is ran everyday at midnight.

* I can't log in to the admin portal
  * When you first set up Petio, you set up a custom password. Make sure you are using the correct password and not your Plex password.

* Wrong username / user does not exist
  * Usernames are case sensitive at this time.

* Can I translate or get Petio in my language?
  * Translations will be apart of the next development phase using i18n strings

* Why does my request have a yellow warning?
  * A TV request without a TVDB ID can't be passed to Sonarr, this is usually because TMDB doesn't have a TVDB ID for this show yet. Petio will check for the TVDB ID as part of a cron and once one is found it will be processed. You can also manualy add one to TMDB.

* Why are all my requests pending?
  * Are your requests being approved? Take a look at the user profiles

* General notifications question
  * The current notification system will undergo an overhaul.

* Will you support Lidarr?
  * Lidarr support is planned

* Backup Option?
  * Backup options are planned including database backup