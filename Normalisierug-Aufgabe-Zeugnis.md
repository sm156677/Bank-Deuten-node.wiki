# Bringe das Zeugnis schrittweise nach 3NF

![Bild](https://github.com/user-attachments/assets/b90949e0-fce3-45d1-bed7-533a1622ec58)

## Vorgehen: alle Attribute werden gesammelt:

## Bringe die Tabelle nach 1NF!

```
1NF-Zeugnis (_Nachname_, _Vorname_,  _Schuljahr_, _Halbjahr_, _Geburtsdaten_, Geburtsort, Beruf,  Fachklasse, Fehlstd, Unentschuldigtefehlstd, _Fächer_, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)
```


## Bringe die Tabelle nach 2NF!


```
1NF-Zeugnis (_Nachname_, _Vorname_,  _Schuljahr_, _Halbjahr_, _Geburtsdaten_, _Fächer_, Fachklasse, Geburtsort, Beruf, Fehlstd, Unentschuldigtefehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)
2NF-Student ( _Nachname_, _Vorname_, _Geburtsdaten_, Geburtsort)

2NF-Zeugnis (_Nachname_, _Vorname_, _Geburtsdaten_, _Zeugnisdatum_, Fehlstd, Unentschuldigtefehlstd, Bestanden, Schulleitung, Bemerkung, Ausstellungsort)

2NF-Klasse (_Fachklasse_, _Schuljahr_, Klassenleitung, Beruf)

2NF-ZeugnisFach (_Nachname_, _Vorname_, _Geburtsdaten_, _Zeugnisdatum_, _Fach_, Note)

2NF-Fach (_Fach_, Lernbereich)
```

