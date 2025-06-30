# Bringe das Zeugnis schrittweise nach 3NF

![Bild](https://github.com/user-attachments/assets/b90949e0-fce3-45d1-bed7-533a1622ec58)

## Vorgehen: alle Attribute werden gesammelt:

## Bringe die Tabelle nach 1NF!

```
Zeugnis (_Nachname_, _Vorname_,  _Schuljahr_, _Halbjahr_, _Geburtsdaten_, Geburtsort, Beruf,  Fachklasse, _Halbjahr_, Fehlstd, Unentschuldigtefehlstd, _Fächer_, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)
```


## Bringe die Tabelle nach 2NF!


```
Zeugnis (_Nachname_, _Vorname_,  _Schuljahr_, _Halbjahr_, _Geburtsdaten_, Beruf,  Fachklasse, _Halbjahr_, Fehlstd, Unentschuldigtefehlstd, _Fächer_, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)

Student ( _Nachname_, _Vorname_, _Geburtsdaten_, Geburtsort)
```

