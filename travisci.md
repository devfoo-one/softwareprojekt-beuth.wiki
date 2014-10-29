TravisCI
========

Grundlagen
----------

-	[travis-ci.org](https://travis-ci.org/) listet alle persönlichen public github repos auf
-	hinzufügen eines Repositorys:
	-	aktivieren auf der travis-ci Website
	-	hinzufügen eines `.travis.yml` Configfiles
	-	pushen eines neuen Commits

### das `.travis.yml` file

-	[.travis.yml file basics](http://docs.travis-ci.com/user/getting-started/#Step-three%3A-Add-.travis.yml-file-to-your-repository)
-	hier wird das sprachspezifische Buildverhalten definiert

### travis-ci für meteor apps

-	[JavaScript (with Node.js) - Documentation - Travis CI](http://docs.travis-ci.com/user/languages/javascript-with-nodejs/)
-	Unit Tests kann man via [Laika - Testing Framework for Meteor](http://arunoda.github.io/laika/) durchführen

```yaml
language: node_js
node_js:
    - "0.10"
before_install:
    - "curl -L http://git.io/ejPSng | /bin/sh"
script: meteor bundle build
```

mit dem Teil hinter `script` kann man dann wohl einen Befehl ausführen

Laika
-----

...

Fragen
------

-	wie sinnvoll ist welche Integration?
	-	nur builden (wenn ja wie?)
		-	`meteor build` testet nichts, es packt nur zusammen
	-	Unit Tests?
