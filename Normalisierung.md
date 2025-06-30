# Normalisierung

These: 20% der Daten werden in Excel verwaltet.

## Was ist der Vorteil einer relationalen Datenbank gegenüber Excel?

* Mit Lese- und Schreibrechten kann gesteuert werden wer, wann, wie zugriff auf welche Daten hat.
* Möglichkeit der Skalierung des Datenspeicherdienstes.
* Kann auch mit größeren und stetig wachsenden Datenmengen umgehen. Excel ist begrenzt und wird ggf. langsamer.
* Bei gleichzeitiger Bearbeitung sind in Excel ggf. Sperrungen der Datei möglich.
* In Excel sind die Daten unter umständen redundant. Datenbanken vermeiden Redundanz. Redundanz bedeutet, dass Daten mehrfach gespeichert werden und sich dadurch evtl. widersprechen. 
*In Datenbanken kann man verhindern, dass Daten gelöscht werden, die an anderer Stelle noch benötigt werden.

Beispiel zur Redundanz in Excel:
```
| Vorname | Nachname | PLZ   | Ort    |
| Pit     | Kiff     | 46325 | Borken |
| Till    | Muster   | 46327 | Borken |
```
In der Beispieltabelle widersprechen sich die Postleitzahlen. Es ist unklar, welche PLZ richtig ist. In Datenbanken werden Daten widerspruchsfrei gespeichert.

## Wie speichern wir Daten in einer Datenbank ab, dass die Fehler oben vermieden werden?

Beispiel: CD-Sammlung

![Bildschirmfoto vom 2025-06-16 07-10-12 1](https://github.com/user-attachments/assets/af6009f3-d952-4291-beb6-8fdb56d93fb8)

## Die Daten werden nun Schrittweise für die Datenbank aufbereitet.

1. Die Daten werden in die erste Normalform (1NF) gebracht
2. Die Daten werden in die zweite Normalform (2NF) gebracht
3. Die Daten werden in die dritte Normalform (3NF) gebracht

Es gilt: 

Eine Tabelle ist in 3NF,wenn sie die Forderungen der 3NF erfüllt und bereits in 2NF ist.

Eine Tabelle ist in 2NF,wenn sie die Forderungen der 3NF erfüllt und bereits in 1NF ist.

## Forderungen der 1NF nach Codd

1. Müssen atomar sein (dürfen nicht mehreren Werten zugeordnet werden können/nicht weiter teilbar). Das geschieht durch einen Primärschlüssel (primary key; PK)
2. Keine mehrfach eindeutig identifizierbar sein.
4. Keine Listen oder Tabellen oder Aufzählungen in einer Zelle. Keine mehrfach vorkommenden Spalten.

### Wir bringen die CD-Sammlung in Schritt 1 nach 1NF

Problem #1: Die Liednamen werden hier aufgezählt.

Problem #2: Zeilen müssen eindeutig identifizierbar sein.

Lösung #1: Die Aufzählung wird aufgelöst, indem für jedes Lied eine weitere Zeile hinzugefügt wird.

Lösung #2: Künstlername + CDTitel + Liedname werden zum zusammengesetzten PK.
```
|**Künstlername** | Geburtsdatum |** CDTitel** | Label | LandKürzel | Land      | **Liedname**          | Spieldauer |
|Santana          | 20.7.47      | Best of     | TCM   | Bra        | Brasilien | Black Magic Woman     | 56:32      |
|Santana          | 20.7.47      | Best of     | TCM   | Bra        | Brasilien | Europa                | 56:32      |
|Santana          | 20.7.47      | Best of     | TCM   | Bra        | Brasilien | Aqua Marine           | 56:32      |
```
1NF_CD-Sammlung (_**Künstlername**_, Geburtsdatum, _**CDTitel**_, Label, LandKürzel, Land, _**Liedname**_, Spieldauer)

### Wir bringen die CD-Sammlung in Schritt 2 nach 2NF

## Forderungen der 2NF nach Codd

* Tabelle muss bereits in 1NF sein.
* Alle nicht Schlüssel-Attribute müssen vollständig abhängig vom Primärschlüssel der Tabelle sein.

Für jedes Nichtschlüsselatriut wird die Frage gestellt: "Können sie mir den Wert geben, wenn ich nur einen Teil des PK habe?"

Also konkret: können sie mir das Geburtsdatum geben, wenn ich ihnen nur den Künstlernamen gebe.

Wenn die Antwort ja ist, wird das Nichtschlüsselatribut in eine neue Tabelle verschoben. Der Künstlername wird der Primärschlüssel der neuen Tabelle.

Die Tabellen sehen jetzt so aus:
```
2NF_CD-Sammlung (_**Künstlername**_, _**CDTitel**_, _**Liedname**_)

Künstler (_**Künstlername**_, Geburtsdatum)

KünstlerCD (_**Künstlername**_, _**CDTitel**_,Label, LandKürzel, Land, Spieldauer)
```

### Wir bringen die Tabelle in 3NF.
1. Tabelle muss in 2NF sein.
2. Es darf keine Abhängigkeiten zwischen Nichtschlüsselattributen geben.

Für jedes Nichtschlüsselattribut ist die Frage zu stellen: "Können sie mir den Wert nennen, wenn ich den Wert eines anderen Nichtschlüsselattributs gebe?"

Konkret: "Können sie mir das Land nennen, wenn ich Ihnen "DE" gebe?"

```
3NF_CD-Sammlung (_**Künstlername**_, _**CDTitel**_, _**Liedname**_)

3NF_Künstler (_**Künstlername**_, Geburtsdatum)

KünstlerCD (_**Künstlername**_, _**CDTitel**_,Label, LandKürzel, Spieldauer)

3NF_Land (Land, _Landkürzel_)
3NF_Label (
...
```

Die Tabelle CD-Sammlung hat keine Nichtschlüsselattribute, also ist die Tabelle automatisch in 3NF wenn sie in 2NF ist.

Künstler hat nur ein Nichtschlüsselattribut, also ist die Tabelle automatisch in 3NF, wenn sie in 2NF ist.

Das Land ist abhängig vom Landkürzel. Sprich, wenn ich DE nenne, weiß ich, dass das Land Deutschland gemeint ist. Das abhängige Attribut wird nun ausgeschnitten und in eine neue Tabelle eingeführt. Das neue Attribut, von dem es abhängt wird zum neuen Schlüsselattriebut.