## Git credentials (GitHub)
1) Login auf [github.com](github.com)
2) Profile > Settings 
3) Developer Settings
4) Personal Access Tokoen (PAT)
5) Genarate Token
6) Save token somewhere safe

<br>

## git CLI
| Schritt | CLI Gefehl | Beschreibung |
| - | - | - |
| 1 | `git init` | Lokaler Ordner wird zu einem git Repo |
| 2 | `git config` | Git Username und E-Mail im Repository hinterlegen <br> `git config --local user.name "Bernardo Beetzo" ` <br> `git config --local user.email "bernhard_beetz@gmx.de" ` <br> Username und Usermail global im Git-Client hinterlegen <br> `git config --global user.name "Bernardo Beetzo" ` <br> `git config --global user.email "bernhard_beetz@gmx.de" `
| 3 | `git clone` | Erzeugt lokale Kopie eines bestehenden Remote Repository <br> `git clone https://github.com/bhb-boy/git-tutorial.git` |
| 4 | `git status` | Zeigt die Dateien an, welche geändert wurden | 
| 5 | `git diff` | Zeigt die sämtliche Veränderungen
| 6 | `git ignore` | Git ignoriert Files/Folders. Mit `echo >> .gitignore` wird das versteckte file erzeugt. <br> Danach können bestimmte Argumente in das File geschrieben werden. Dabei gibt es vershiedene Schreibweisen für unterschiedliche Use-cases: <br> 1) Bestimmtes File ignorieren: <br> &nbsp; &nbsp; `beispiel.py` <br> 2) Bestimmte Dateitypen ignorieren: <br>  &nbsp; &nbsp; `*.py` <br> 3) Kompletten Ordner ignorieren: <br>  &nbsp; &nbsp;  `privater_code/` 
| 7 | `git add` | Schreibt lokale Änderungen in den sog. Staging Bereich. Alle geänderten Dateien werden angezeigt und können mit: <br> 1) `git add .`  Mit Punkt werden alle Änderungen gestaged <br> 2.) `git add README.md` Staged einzelne Dateien 
| 8 | `git restore` | Nimmt gestagede Änderungen zurück. <br> Mögliche Option sind: <br> 1) `git restore --staged README.md` <br> 2) `git restore --staged .`
| 9 | `git commit` | Deklariert Änderungen aus der Staging Area in das Repository <br> `git commit -m "commit message"`
| 10 | `git log` | Zeigt eine Übersicht aller Änderungen mit einer Commit ID an.
| 11 | `git show` | Zeigt nur die letzte Änderung am Repostory an. Arbeit ähnlich wie `git diff` aber auf Commit Ebene. <br> Wenn eine ältere Änderung als die letzte betrachtet werden soll, dann kann mit `git log` der Hash Wert des gewünschten Commits verwendet werden um die Änderungen zu betrachten. `git show $COMMIT-ID`
| 12 | `git reset --soft HEAD^` | Macht den letzten Commit rückgängig. <br> Wenn mehrere der letzten Commits zurück genommen werden sollen, dann <br> `git reset --soft HEAD^^` 2 Commits <br>  `git reset --soft HEAD^^^` 3 Commits usw. <br> Wenn nur ein Commit rückgängig gemacht werden soll, dann Suche mit `git show` den gewünschten Hash Wert heraus und resette diesen.

<br>

## Branches

| Vorbereitung |Steps| Zum arbeiten mit Branches wird das git-tutorial innerhalb dieses Repos erneut hinein geclont |
| --- | --- | --- |
| 0 | pwd | ` ~/share/github/git-tutorial`
| 1 | clone | `git clone https://github.com/bhb-boy/git-tutorial.git`
| 2 | cd | `cd git-tutorial/` |
| 3 | `git branch` | Zeigt alle Branches an | 
| 4 | `git branch $BRANCHNAME` | Erstellt ein Branch $BRANCHNAME | 
| 5 | `git checkout $BRANCHNAME` | Wechselt in den erstellten Branch
| 6 | `git branch feature-1` | Beispielhaft wird ein  feature-1 Branch erzeugt |
| 7 | `git checkout faeture-1` | Beispielhaft gewechselt in Branch feature-1 | 

<br>

### Branch 1

| Vorbereitung |Steps| Erstelle nun im `feature-1` Branch eine neue Datei `main.js` |
| --- | --- | --- |
| 7 | `git checkout faeture-1` | Wechsel in Branch feature-1 | 
| 1 | `echo "neues JS File" > main.js`  | Neues File `main.js` erstellt
| 2 | `git add main.js` | `main.js` im `feature-1` deklariert
| 3 | `git commit -m "main.js"` | `main.js` in `main` Branch des `feature-1` Branches commited 
| 4 | Prüfe mit `ll` ob die Datei `main.js` vorhanden ist. | Diese sollte vorhanden sein
| 5 | `git checkout main` | Wechsel zurück in den `main` des `feature-1` branch
| 6 | Prüfe mit `ll` ob die Datei `main.js` vorhanden ist. | Diese sollte **nicht** vorhanden sein

#### Ergebnis

In dem geclonten `git-tutorial` innerhalb des eigentlichen `git-tutorial` sind zwei Branches, `main` und `feature-1` <br>
Dieser Clone im Clone Branch `feature-1` enthält die Datei `main.js` <br> Nach dem zurück wechseln in den Clone in Clone Branch  `main` ist die `main.js` nicht vorhanden <br>
Das ist er eigentliche magic von gitlab. Viele Entwickler können zusammen an einem Baum entwickeln und kommen sich nicht gegenseitig in die Quere da sie in unterschiedlichen Branches arbeiten.

### branch 2

| Vorbereitung |Steps| Erstelle nun eine neue Datei im `feature-2` Branch |
| --- | --- | --- |
| 1 | `git checkout main` | Switchback to main | 
| 1 | `git checkout -b feature-2` | Erzreugt einen neuen Branch und wechselt in diesen hinein |
| 2 | `git branch` | Zeigt das man sich im `feature-2` Branch befindet |

### branch 3

| Vorbereitung |Steps| Wechsel in `feature-1` erstelle `feature-2a` Branch |
| --- | --- | --- |
| 1 | `git checkout feature-1` | wechselt in den `feature-1` branch
| 2 | `git checkout feature-2a` | Verzweigung von `feature-1` nach `feature-2a`
| 3 | `git branch -d feature-2` | löscht den `feature-2` branch

### branch 4

| Vorbereitung |Steps| Wechsel in `feture-3` erstelle dort ene Datei |
| --- | --- | --- |
| 1 | `git checkout feature-3` | wechselt in `feature-3`
| 2 | `echo > test.py` | erstellt in `feature-3` die `test.py`
| 3 | `git checkout main` | wechsel in `main`
| 4 | `git branch -d feature-3` | löscht `feature-3`

### Löschen von Branches

| Vorbereitung |Steps| Wenn `-d` nicht hilft, dann `-D` |
| --- | --- | --- |
| 1 | `git checkout feature-1` | 
| 2 | `echo test.py` | 
| 3 | `git add .` | 
| 4 | `git checkout main` | 
| 5 | `git branch -d feature-1` | `-d` Fehler `feature not fully merged` |
| 6 | `git branch -D feature-1` | `-D` Löscht `feature-1` branch|

#### Ergebnis

Es können verschiedene branches gebaut werden, die voneinander unabhängig sind. <br>
Veränderungen in einem Branch sind in einem anderen branch nicht wieder zu finden. <br>
Es sollte immer in branches gearbeitet werden, niemals in `main` branch <br>

<br>

### git push

| | | |
|-|-|-|
| 1 | `git checkout feature-2a` | wechselt in `feature-2a` |
| 2 |  `echo > test.py` | erzeugt test.py in `feature-2a` |
| 3 | `git add .` | deklarieren der `test.py` |
| 4 | `git commit -m "hinzugefügte Datei test.py"` | stageing der `test.py` |
| 5 | `git push -u origin feature-2a` | push der `test.py` in das Github Repository |

#### Ergebnis

Auf [github.com](https://github.com/) gesschaut ist im `main` branch die Datei `test.py` nicht zu sehen. <br> Wechsel in den `feature-2` branch. Dort ist die `test.py` zu sehen.

<br>

### git merge

| | | |
|-|-|-|
| 1 | `git checkout main` | wechsel in main branch | 
| 2 | `ls -la` | No `main.js`, no `test.py` | 
| 3 | `git checkout feature-2a` | wechsel in `feature-2a` branch |
| 4 | `ls -la` | existing `main.js`, existing `test.py` | 
| 5 | `git checkout main` | wechsel in main branch | 
| 6 | `git branch -b feature-1` | Erzeugt einen `feature-1` branch aus `main` und wechselt in diesen hinein |
| 7 | `git merge --no-ff feature-2a` | merged die features aus `feature-2a` in `feature-1` |
| 8 | `git checkout -b feature-3` | Erzeugt einen `feature-3` branch in `feature-1` | 
| 9 | `git branch -D feature-3` | löscht den `feature-3` branch in `feature-1` |
| 10 | `git branch -D feature-2a` | löscht den `feature-2a` branch in `feature-1` |
| 11 | `git branch` | Zeigt das nur noch `main` und `feature-1` vorhanden sind | 
| 12 | `git push -u origin feature-1` | Das gemergte `feature-1` branch wird nach github gepushed |

<br>
<br>
#### Hübsche Shortcuts

| Shortcut | Bedeutung | 
| -------- | --------- | 
| `code .` | Öffnen des Folders in vscode |
| `open .` | Offnen des Folders im Explorrer |

<br>

[hier-der-kurs-auf-udemy](https://gdv-dl.udemy.com/course/git-hands-on-cli/learn/lecture/30327804#overview)# git-tutorial
