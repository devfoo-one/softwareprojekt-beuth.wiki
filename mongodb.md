MongoDB
=======

Cheatsheet
----------
Gegenüberstellung von MongoDB und SQL Befehlen: http://docs.mongodb.org/manual/reference/sql-comparison/


Benutzung
---------

*mit der Collection `foo` über die Konsole*

### Objekt der Collection hinzufügen

```
db.foo.insert({title: "A new post"});
```

### Objekte auslesen

```
db.foo.find(criteria, projection)
```

#### Alle Objekte

```
db.foo.find();
```
