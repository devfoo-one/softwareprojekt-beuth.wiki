TravisCI
========

Grundlagen
----------

-	[travis-ci.org](https://travis-ci.org/) listet alle persönlichen public github repos auf
-	hinzufügen eines Repositorys:
	-	aktivieren auf der travis-ci Website
	-	hinzufügen eines `.travis.yml` Configfiles
	-	pushen eines neuen Commits

Build Lifecycle
---------------

-	[Build Configuration - Documentation - Travis CI](http://docs.travis-ci.com/user/build-configuration/)
-	[Travis CI Build Lifecycle](http://docs.travis-ci.com/user/build-lifecycle/)

### Build Stages

### 1. `before_install`

hier können zusätzliche Abhängigkeiten des Projekts wie z.B. Ubuntu Packages oder custom Services installiert werden.

### 2. `install`

### 3. `before_script`

-	den Build für das Testen vorbereiten

### 4. `script`

der eigentliche Test. Wenn diese Stage nicht explizit in `.travis.yml` konfiguriert wurde, tritt ein sprachspezifischer default in Kraft. z.B. werden node.js standardmäßig via `npm test` getestet

### 5. `after_success` or `after_failure`

-	Sachen die getan werden sollen wenn der Build erfolgreich war oder failed
-	`after_success` wäre z.B. Dokumentation generieren, deployen
-	`after_failure` wäre z.B. Logs wegschicken

### 6. `after_script`

Wenn ein Befehl innerhalb der Stages `before_install`, `install` oder `before_script` einen exit-code != 0 zurückgibt wird der Build als **errored** gekennzeichnet. Innerhalb der Stufe `script` als **failed**.

das `.travis.yml` file
----------------------

-	[.travis.yml file basics](http://docs.travis-ci.com/user/getting-started/#Step-three%3A-Add-.travis.yml-file-to-your-repository)
-	hier wird das sprachspezifische Buildverhalten definiert

Beispiel:

```yaml
    language: node_js
    node_js:
      - "0.10"
    before_install:
      - "curl -L http://git.io/3l-rRA | /bin/sh"
    services:
      - mongodb
    env:
      - LAIKA_OPTIONS="-t 5000"
```

Neben den Stages gibt es hier noch weitere Optionen.

### `services`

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
