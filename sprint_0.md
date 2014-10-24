Sprint 0
========

bla

Technologien
------------

-	meteor
-	bootstrap
-	JQuery
-	JQueryUI
-	Planungstool JIRA
-	github

Fragen?
-------

-	**ist ein Modulframework wie `require.js` noch erforderlich oder reicht meteor an sich?**

	-	generell wird wohl eh von node das komplette js Zeugs beim start geladen
	-	Die Ladereihenfolge ist auch festgelegt

		-	je tiefer der Ordner desto eher wird geladen
		-	dann alphabetisch

-	**Rechte für JIRA (z.B. Issues löschen...)**

	-	aaaand its done.

-	**kriegen wir das github-repo an JIRA geknüpft?**

	-	Daniel kümmert sich darum

-	**gibt es Infrastruktur zum deployen?**

	-	[Third-Party Buildpacks | Heroku Dev Center](https://devcenter.heroku.com/articles/third-party-buildpacks)

-	**gibt es CI Tools?**

	-	[Travis CI: Continuous Integration and Deployment That Just Works](https://travis-ci.com/)

-	**git branches Einteilung?**

	-	[Git-Workflows und -Tutorials | Atlassian](https://www.atlassian.com/de/git/workflows)

-	**Welche Lizenz?**

	-	Daniel empfiehlt *MIT - Lizenz*
	-	[The MIT License (MIT) | Open Source Initiative](http://opensource.org/licenses/MIT)
	-	generell [Open Source Licenses | Open Source Initiative](http://opensource.org/licenses)

Feedback
--------

### Sprint Meeting Agenda (generell)

1.	Sprint Review (Demo des letzten Sprints)
2.	Sprint Retrospektive (Was ist gut gelaufen, was geht besser, was ist nicht so gut gelaufen?)
3.	Sprint Planung des nächsten Sprints
	-	Welche Elemente des Backlogs schaffen wir im nächsten Sprint

### Feedback Sprint0

#### 1. Sprint Review

-	Antworten und Entscheidungen siehe oben

#### 2. Sprint Retrospektive

*diesmal ausgelassen*

#### 3. Sprint Planung Sprint1

-	Festlegung: 14 tägige Sprints
-	Vor jedem Ticket wird ein Estimate abgegeben und am Ende wird verglichen wie weit man daneben lag
	-	[Scrum Poker Tool - kreuzwerker GmbH](https://scpo.kreuzwerker.de/)

##### weiteres Vorgehen

-	Daniel legt Epics und Userstorys mit Akzeptanzkriterien an
-	Einarbeitung meteor
-	TravisCI integrieren
-	heroku zum laufen kriegen
-	git-flow anschauen
-	[Scrum-Primer](http://www.scrumprimer.org/) anschauen
-	erster "echter" Sprint wird Sprint2
