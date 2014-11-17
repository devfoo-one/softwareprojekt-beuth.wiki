## Lokale branch löschen
`git branch -d lokaleBranchName`

Note: Man kann die branch auf der man sich gerade befindet nicht löschen. Also vorher `git checkout master` um auf master zu wechseln.

## Remote branch löschen
Am besten über die GitHub Grabo!

`git push origin :remoteBranchName`

## Lokale branch Liste mit der remote banch Liste synchronisieren
`git fetch -p` (oder `--purne`)

Falls jemand anderes die remote branch schon gelöscht hat, die Referenz darauf lokal aber noch existiert, wird die Referenz gelöscht.