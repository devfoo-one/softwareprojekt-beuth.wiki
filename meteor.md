meteor
======

Grundlagen
----------

### empfohlene Ordnerstruktur

-	`/server` code only runs on the server
-	`/client` code only runs on the client
-	`/lib` gets loaded before anything else
-	`/public` static assets (images, fonts ...)
-	Any `main.*` file is loaded after everything else

*everything else runs on server and client*

### Templates

Die meteor Template Engine nennt sich wohl Spacebars. [Hier ist die Doku dazu](https://github.com/meteor/meteor/blob/devel/packages/spacebars/README.md)

Notizen zu [Discover Meteor - Learn how to build real-time JavaScript web apps ...](https://www.discovermeteor.com/)
--------------------------------------------------------------------------------------------------------------------

### meteorite wird seid Node 0.9.0 nicht mehr benötigt

Auf Seite 11 wird empfohlen das npm-package meteorite zu installieren. Laut der Doku zu meteorite wird das allerdings nicht mehr benötigt. Es sieht auf den ersten Blick erstmal so aus als ob es keinen wirklichen Unterschied gibt ob man das Projekt mit

```
mrt create microscope
```

oder

```
meteor create microscope
```

anlegt.

Auf Seite 12 wird durch `
mrt add bootstrap`

ein [Atmosphere](https://atmospherejs.com)-Bootstrap-Package installiert. Das lässt sich ohne `mrt` via `
meteor add bootstrap` tun.
