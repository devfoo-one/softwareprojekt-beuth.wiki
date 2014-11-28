Heroku
======


Mit Heroku Deployen
-------------------
**This is outdated!!!**
**Be sure to not read this (after you read this)**
###Vorbereitungen:
1. Bei www.Heroku.com anmelden.
2. Den [Heroku Toolbelt hier](https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up) downloaden.
3. Eine Kommandozeile im Verzeichnes des lokalen git-repos aufmachen.
4. Mit `heroku login` eine Verbindung zum Heroku Server herstellen.
5. `heroku keys:add` um den public git ssh key bei Heroku zu hinterlegen.
6. `heroku git:remote -a staffingdashboard` damit wird eine git remote für Heroku angelegt auf die später gepusht werden kann.
7. `heroku config:add BUILDPACK_URL=https://github.com/oortcloud/heroku-buildpack-meteorite.git` Deploy-bug-wegmach-Voodoo

###Deployment:

Zum tatsächlichen deployen einfach `git push heroku master` ausführen.

***

Die Seite ist erreichbar unter https://staffingdashboard.herokuapp.com/