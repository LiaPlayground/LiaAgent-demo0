<!--
author:   LiaScript-Team
email:    LiaScript@web.de
version:  1.0.1
repository: https://github.com/LiaPlayground/LiaAgent-demo0
edit:     true
language: de
narrator: Deutsch Female
comment:  Kurze Demo der Möglichkeiten des LiaAgent für die Projektleitung im Projektverbund.

import:   https://raw.githubusercontent.com/LiaTemplates/Algebrite/0.7.1/README.md
          https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/0.5.1/README.md
          https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.3.5/README.md
          https://raw.githubusercontent.com/LiaTemplates/Lia-Circuits/0.1.0/README.md
          https://raw.githubusercontent.com/LiaTemplates/linux-shell/0.1.0/README.md
-->

# LiaAgent

Diese Seite zeigt in sechs Folien, was ein LiaScript-Kurs kann – und wie der LiaAgent ihn zusammen mit Ihnen baut. Auf jeder Folie sagen Sie zuerst voraus, was passieren wird, dann probieren Sie es aus. Weiter geht es mit dem Pfeil nach rechts.

!?[Video zum LiaAgent](https://www.youtube.com/watch?v=8gTEWlM4KXs&start=70)

**So entstand diese Seite:** Im Chat der Vorschau hat der Planungsassistent Thema, Zielgruppe und Ziele erfragt und als Rahmen gespeichert. Die Bausteine hat ein Mensch ausgewählt; der Assistent hat ihre Anleitungen gelesen, die Folien geschrieben und vor dem Speichern gezeigt. Geschrieben wurde jedes Mal erst nach einer Bestätigung.

Was hat bei dieser Seite ein Mensch entschieden – nicht der Assistent?

- [[X]] die Auswahl der Bausteine
- [[ ]] die Schreibweise der Quizfragen
- [[X]] die Zielgruppe der Seite
- [[ ]] die Beispiele für die Bausteine

## Algebrite – rechnen mit Termen

Algebrite rechnet mit Termen direkt im Browser. Erst die Vorhersage – jede gleichwertige Schreibweise zählt, also auch `x*2` oder `2*x`:

Die Ableitung von x² − 1 ist [[2x]]
@Algebrite.check(2*x)

Jetzt nachrechnen: Ändern Sie die erste Zeile zu `d(x^2 - 1, x)` und führen Sie den Block erneut aus.

```Maxima
d(x^3 + 2x, x)      # Ableitung nach x
expand((x + 2)^2)   # ausmultiplizieren
```
@Algebrite.eval

## Lia-ChemLab – ein Labor auf der Folie

Im Reagenzglas sind 8 ml Salzsäure, ein Thermometer steckt darin. Gleich kommt Magnesiumband dazu. Was zeigt das Thermometer?

- [( )] Die Temperatur fällt.
- [(X)] Die Temperatur steigt.
- [( )] Die Temperatur bleibt gleich.

Jetzt ausprobieren: Reagenzglas antippen, unter „Zugeben“ das Magnesiumband wählen. Mit der Leiste unter der Fläche halten Sie die Reaktion an und spulen sie zurück.

```json @ChemLab.sim
{"bench":[
  {"type":"testtube","contains":[{"reagent":"HCl 1M","ml":8}]},
  {"type":"thermometer","in":"testtube1"}
 ],
 "shelf":["Mg ribbon"]}
```

## Pyodide – Python auf der Folie

Hier läuft echtes Python im Browser, ohne Installation. Aus `range(3)` wird gleich `range(5)` – wie viele Zeilen gibt das Programm dann aus?

- [(X)] fünf Zeilen
- [( )] drei Zeilen
- [( )] sechs Zeilen

Jetzt ausprobieren: Ändern Sie die 3 in eine 5 und führen Sie den Block erneut aus.

```python
for i in range(3):
    print("Hallo Projektverbund, Runde", i)
```
@Pyodide.eval

## Lia-Circuits – Schaltungen bauen

Tippen Sie den Schalter an: Die Lampe leuchtet, der Strom wandert als Punkte durch die Leitung.

```json @Circuits.sim
{"view":"picture",
 "parts":[
  {"type":"battery","x":3,"y":4,"rot":1,"value":4.5},
  {"type":"switch","x":6,"y":2,"closed":false},
  {"type":"lamp","x":10,"y":2}
 ],
 "wires":[
  [3,3,3,2,5,2],
  [7,2,9,2],
  [11,2,11,6,3,6,3,5]
 ]}
```

Statt des Schalters kommt eine zweite, gleiche Lampe in Reihe dazu. Wie leuchten die Lampen dann?

- [( )] heller als die eine Lampe vorher
- [( )] genauso hell wie die eine Lampe vorher
- [(X)] schwächer als die eine Lampe vorher

```json @Circuits.sim
{"view":"picture",
 "parts":[
  {"type":"battery","x":3,"y":4,"rot":1},
  {"type":"lamp","x":6,"y":2},
  {"type":"lamp","x":10,"y":2}
 ],
 "wires":[
  [3,3,3,2,5,2],
  [7,2,9,2],
  [11,2,11,6,3,6,3,5]
 ]}
```

## linux-shell – ein Terminal im Browser

Ein simuliertes Linux läuft ganz im Browser; angemeldet sind Sie als `anna`. Welcher Befehl legt die leere Datei `report.txt` an?

- [( )] `cat report.txt`
- [(X)] `touch report.txt`
- [( )] `ls report.txt`

Jetzt ausprobieren – der Knopf darunter prüft, ob die Datei da ist:

@Linux.terminal

**Aufgabe:** Legen Sie die Datei `report.txt` in Ihrem Heimatverzeichnis an.

@Linux.check(default, test -f /home/anna/report.txt)
