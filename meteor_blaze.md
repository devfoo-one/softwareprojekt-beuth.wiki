Blaze
=====

### Ein Template mit einem beliebigen Datenkontext an eine beliebige Stelle rendern

`Blaze.renderWithData(templateOrView, data, parentNode, [nextNode], [parentView])`

-	`templateOrView` - das zu rendernde Template

-	`data` - Datenkontext, Objekt

-	`parentNode` - DOM Knoten unter dem das Template eingefügt werden soll

-	`nextNode` - optional, hänge das Template unter `parentNode`, aber vor `nextNode` ein

-	`parentView` - ???

#### Beispiel

*Ein Template namens `employeeInput` mit den Daten eines Objekts `data` befüllen und es anschließend innerhalb der `<div id="editEmployeeFormInsert"` rendern*

`Blaze.renderWithData(Template.employeeInput, data, $("#editEmployeeFormInsert").get(0));`

-	`get(0)` weil hier ein konkretes DOM-Objekt stehen muss. `get(0)` bedeutet einfach er soll das erste gefundene Objekt aus der Query nehmen
