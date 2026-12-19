# Änderungen

## 1.10.4

- Neu eingelegte Chip-Rollen werden wieder automatisch erkannt und abgebucht: Lässt Bambuddy einen Chip-Platz ohne Zuordnung (weil mehrere Lager-Rollen passen und eine angebrochen ist), ordnet die App selbst zu. Sie nimmt die älteste noch nicht angebrochene passende Lager-Rolle und verknüpft den Chip damit, so wie es vor Bambuddy 1.4.0 lief. Passt keine unangebrochene und mehr als eine angebrochene, bleibt der orange Hinweis zum Zuordnen von Hand

## 1.10.3

- Verbrauch wurde nicht mehr abgebucht, wenn eine Chip-Rolle (Bambu-RFID) neu eingelegt wurde: Seit Bambuddy 1.4.0 legt Bambuddy dafür keine eigene Rolle mehr an, sondern fragt nach, welche Lager-Rolle es ist, sobald mehrere passen und eine davon angebrochen ist. Bis zur Antwort bleibt der Platz ohne Zuordnung und kein Gramm wird abgezogen. Die App zeigt solche Plätze jetzt orange als „Chip-Rolle ohne Zuordnung“ und im Hinweis „Rolle im Drucker ohne Zuordnung“
- „Lager-Rolle zuordnen“ auf einem Chip-Platz verknüpft den Chip gleich mit der gewählten Lager-Rolle, damit Bambuddy sie beim nächsten Einlegen selbst erkennt

## 1.10.2

- Reiter Verbrauch: Im Fenster „✎ Korrigieren“ gibt es „Druck löschen“. Der Druck verschwindet aus dem Verbrauch, das Filament geht zurück auf die Rolle(n); mit zwei Bestätigungen. In Bambuddys Archiv bleibt der Druck stehen
- Kalibrierung des Druckers (z. B. auto_cali_for_user_param): Bambuddy bucht dafür die Differenz der AMS-Prozentanzeige ab, oft 10 g oder mehr. Die App korrigiert solche Abbuchungen jetzt automatisch einmalig auf 2 g (einstellbar unter „Gramm pro Kalibrierung“) und schreibt die Differenz der Rolle gut. Auch schon vorhandene Kalibrier-Abbuchungen werden beim ersten Start korrigiert. Danach lässt sich der Wert wie gewohnt mit „✎ Korrigieren“ ändern
- Wurde eine Rolle nur durch eine Kalibrierung leer und deshalb archiviert, kommt sie nach der Korrektur automatisch ins Lager zurück

## 1.10.1

- Unter ☰ hat jede Rolle den Knopf „Ins Archiv“: genau diese Rolle ausbuchen, wiederherstellbar im Reiter Archiv
- Endgültig löschen (Rolle, Rolle im Archiv, ganze Sorte) braucht jetzt zwei Bestätigungen: erst den Hinweis, dann den Regler
- Enthält wieder alles aus 1.10.0 (Übersicht „Im Drucker“, Filter beim Zuordnen), das mit dem Upload von 1.9.2 verloren gegangen war

## 1.10.0

- Neu im Lager oben: „Im Drucker“ zeigt je Drucker und AMS jeden Platz mit Farbe, Sorte und Restgewicht der eingelegten Rolle. Plätze ohne Zuordnung sind orange markiert, leere gestrichelt. Antippen öffnet die Rollen der Sorte bzw. das Einlegen. Mit „Ausblenden“ zuklappbar (pro Gerät gemerkt)
- „In Drucker einlegen“ über „Lager-Rolle zuordnen“: neue Filter Hersteller und Material über der Rollenauswahl. Das Material ist aus dem gemeldeten Material des Platzes vorausgewählt (z. B. „PLA Basic“ → PLA), die Zahlen zeigen, wie viele Rollen passen
- Archivierte Rollen erscheinen beim Zuordnen eines Platzes nicht mehr in der Auswahl

## 1.9.1

- Archiv: Rollen lassen sich mit dem Papierkorb endgültig löschen (mit Bestätigung, braucht das Recht „Rollen ausbuchen/löschen“)

## 1.9.0

- Leere Rollen (0 g übrig) kommen automatisch ins Archiv, sobald sie keinem Drucker-Platz mehr zugeordnet sind, und zählen nicht mehr im Lager mit. Abschaltbar in der Konfiguration unter „Leere Rollen archivieren“
- Neuer Reiter „Archiv“: alle ausgebuchten Rollen, je Sorte zusammengefasst, mit Filter nach Hersteller und Material und Suche. Pro Rolle siehst du, wann und ob automatisch ausgebucht wurde, und kannst sie wiederherstellen
- Warenkorb im Archiv setzt eine volle Rolle derselben Sorte auf die Einkaufsliste. Gibt es die Sorte im Lager nicht mehr, wird beim Eintreffen die archivierte Rolle als Vorlage genommen (Farbe, Gewicht, Preis), aber als volle Rolle eingebucht

## 1.8.1

- Hinweise „Chip erkannt und deiner Lager-Rolle zugeordnet“ lassen sich mit ✕ einzeln oder mit „Alle ausblenden“ wegklicken; ausgeblendet ist für alle Benutzer und Geräte

## 1.8.0

- Neuer Filter „Restmenge“ im Lager: „Knapp oder leer“, „Leer“, bis 250 g, 500 g, 1 kg, 2 kg oder ein eigener Wert in Gramm. Gezählt wird, was von der Sorte insgesamt noch übrig ist (Lager und Drucker). Lässt sich mit den anderen Filtern kombinieren, so siehst du z. B. alle PLA-Sorten unter 500 g auf einen Blick und setzt sie auf die Einkaufsliste

## 1.7.2

- „Drucke ohne Abbuchung“ zeigt jetzt auch Drucke mit Status „aborted“ und Drucke, für die Bambuddy keine Grammzahl kennt (z. B. Datei vom internen Speicher); die Menge trägst du dann selbst ein
- Neu „+ Druck von Hand nachtragen“ im Reiter Verbrauch: Name, Drucker, Zeitpunkt, Rolle und Gramm selbst eingeben, für Drucke, die weder abgebucht noch im Archiv sind

## 1.7.1

- Rollenauswahl mit Farbpunkt beim Nachtragen, Umbuchen und Einlegen, auch in der aufgeklappten Liste
- „Umbuchen auf“ steht jetzt in voller Breite unter der Rolle, auch auf dem Handy gut lesbar

## 1.7.0

- Reiter Verbrauch: neuer Abschnitt „Drucke ohne Abbuchung“. Die App vergleicht Bambuddys Archiv der letzten 30 Tage mit den Abbuchungen und zeigt fertige oder abgebrochene Drucke, bei denen keine Rolle belastet wurde (z. B. weil keine Rolle zugeordnet war)
- „Rolle nachtragen“ öffnet den Druck mit der Menge aus dem Archiv und schlägt zuerst eine Rolle vor, die in diesem Drucker steckt und zum Material passt; „Ausblenden“ für Drucke, die nicht abgebucht werden sollen
- Korrigieren: Jede Abbuchung lässt sich auf eine andere Rolle umbuchen. Die falsche Rolle bekommt die Menge zurück, die richtige wird belastet
- Braucht das Recht „Verbrauch korrigieren“; anzeigen dürfen alle, die den Reiter Verbrauch sehen

## 1.6.1

- Hinweis „Rolle im Drucker ohne Zuordnung“ wieder für die externe Spule bei Druckern ohne AMS (z. B. A1 Mini); bei Druckern mit AMS bleibt er dort aus

## 1.6.0

- 13 Schriftarten zur Auswahl, in der App mitgeliefert, damit sie auf jedem Gerät gleich aussehen: Inter, Roboto, Open Sans, Source Sans 3, Atkinson Hyperlegible, Lexend, Nunito, Comfortaa, Montserrat, Oswald, Merriweather, Roboto Slab, JetBrains Mono (plus Standard des Geräts)
- Schriftgrössen relativ zur Grundschrift des Geräts (rem): Wer dort grössere Schrift eingestellt hat, bekommt sie auch in der App
- Aktiver Reiter oben als gefüllte grüne Fläche, deutlich besser zu sehen

## 1.5.0

- Benutzergruppen mit einzelnen Rechten im Reiter Benutzer: welche Reiter eine Gruppe sieht und was sie darf (Einkaufsliste, Rollen hinzufügen, ausbuchen/löschen, Restgewicht und Lagerplatz, Sorten, Drucker, Verbrauch, Hersteller, Lagerplatz-Icons, Design)
- Admin hat immer alle Rechte; wer in der Konfiguration als admin steht, bleibt immer Admin
- Bestehende Rechte aus der Konfiguration werden als Gruppen Ansehen, Erfassen und Bearbeiten übernommen; Rollen hinzufügen und entfernen darf anfangs nur Admin
- Einkaufsliste zeigt, wer einen Eintrag wann gemacht hat

## 1.4.0

- Neuer Reiter „Design“: Schriftart für Titel und für Text, Schriftgrösse für Titel, Text und Beschreibungen einzeln; gilt pro Benutzer auf allen Geräten, mit Vorschau
- Einzelne Rolle in der Rollenübersicht löschen (endgültig, mit Bestätigung)
- Ganze Sorte löschen unter „Sorte bearbeiten“, zur Sicherheit mit Wisch-Bestätigung
- Ausbuchen-Knopf heisst jetzt „−1“

## 1.3.14

- Kein Hinweis „Rolle im Drucker ohne Zuordnung“ mehr für die externe Spule: Der Drucker hat dort keinen Sensor und meldet den zuletzt eingestellten Filamenttyp auch ohne Rolle

## 1.3.13

- Hinweis „Diese Sorte gibt es schon“ nur noch bei gleichem Hersteller, Material, Typ und Farbname; eine ähnliche Farbe allein löst ihn nicht mehr aus
- Eigene Auswahlliste beim Tippen (Hersteller, Material, Typ, MDI-Icons): grösser, weich scrollend, breitere Scrollbar, mit Pfeiltasten bedienbar
- Lagerplatz-Fenster hat keine waagrechte Scrollbar mehr

## 1.3.12

- Im Lager ist jeder Hersteller nach Material unterteilt, jeweils mit Überschrift und Anzahl Rollen
- Umschalter Kacheln / Liste neben „Neues Material“; die Wahl wird pro Benutzer gespeichert und gilt auf allen Geräten

## 1.3.11

- Hersteller löschen (Papierkorb im Reiter Hersteller), nur möglich, wenn dem Hersteller keine Rolle mehr zugewiesen ist; Webseite und Logo werden mit entfernt

## 1.3.10

- Transparente und durchscheinende Farben: neues Feld „Deckkraft“ beim Material, und der Hex-Code darf 8-stellig sein (#RRGGBBAA wie in Bambu Studio)
- Durchsichtige Farben werden wie in Bambu Studio über einem Schachbrett angezeigt

## 1.3.9

- Korrigierte Abbuchungen gehen auch ins Bambuddy-Archiv (Gramm und Materialkosten des Drucks)
- Ist der Druck im Archiv schon gelöscht oder fehlt das Recht dafür, gibt es einen Hinweis statt eines Fehlers; die Rolle wird trotzdem korrigiert

## 1.3.8

- Lagerplatz-Icons auch als Material Design Icon wie in Home Assistant, z. B. `mdi:fridge`, mit Vorschlägen beim Tippen und Vorschau
- Die Icons werden beim Installieren der App einmal mitgeladen, danach geht nichts mehr ins Internet

## 1.3.7

- Neuer Reiter „Lagerplätze“: pro Lagerplatz ein Icon wählen (Regal, Trockner, Kiste, Schublade, Schrank, Beutel) oder ein eigenes Bild hochladen; ohne Auswahl gilt das Regal
- Lagerplätze werden nicht mehr am Namen erkannt

## 1.3.6

- Einheitliche Linien-Icons statt Emojis
- Rollen im Drucker zeigen das Druckerbild aus Bambuddy
- Lagerplätze mit Icon: Trockner (erkannt am Namen, z. B. „Chitu“, „Trockner“, „Dryer“) oder Regal

## 1.3.5

- Abbuchung eines Drucks korrigieren („✎ Korrigieren“ im Reiter Verbrauch): Gramm pro Rolle ändern oder eine nicht abgebuchte Rolle nachtragen; die Differenz wird direkt bei der Rolle verbucht

## 1.3.4

- Verbrauch nach Druckauftrag: pro Rolle Gewicht vorher, abgebucht und danach

## 1.3.3

- Neuer Reiter „Verbrauch“: jede Abbuchung mit Datum, Uhrzeit, Rolle, Druck und Gramm, dazu Summen und Verbrauch nach Sorte für 7, 30, 90 Tage oder alles

## 1.3.2

- Dunkles Design ist Standard auf allen Geräten
- Schalter Hell/Dunkel oben rechts, wird pro Home-Assistant-Benutzer gespeichert und gilt auf allen Geräten

## 1.3.1

- Lagerplatz pro Rolle im Fenster „☰“ änderbar

## 1.3.0

- Rollen in den Drucker einlegen (AMS-Platz oder externe Spule) und wieder herausnehmen, damit Bambuddy auch bei Rollen ohne Chip den Verbrauch abzieht
- Hinweis, wenn eine Rolle im Drucker steckt, die keiner Lager-Rolle zugeordnet ist
- AMS-Platz auf jeder Kachel
- Rollen einzeln ansehen: Restgewicht, Platz, Wert und letzte Drucke mit Verbrauch
- Restgewicht pro Rolle ändern, direkt oder mit dem Gewicht von der Waage
- Leergewicht der Spule und Preis pro kg je Sorte, Lagerwert in der Übersicht

## 1.2.0

- Logos werden nicht mehr automatisch aus dem Internet geholt; nur Admins laden sie hoch (PNG, JPG, WebP, GIF)
- Ohne Logo wird nur der Herstellername angezeigt
- Webseite pro Hersteller als Link im Lager und auf der Hersteller-Seite

## 1.1.0

- Benutzerrechte in der App-Konfiguration (kein, ansehen, erfassen, bearbeiten, admin)
- Eintrag in der Seitenleiste für alle Home-Assistant-Benutzer
- Filter nach Hersteller, Material, Farbe und Lagerort, mit Mehrfachauswahl
- Angebrochene Rollen, Lagerplatz und „zuletzt verwendet“ auf jeder Kachel
- Sorten bearbeiten, Hex-Code bei der Farbe, Rollen ausbuchen
- Bestätigung vor jedem Ein- und Ausbuchen
- Farbe wird bei neuen Rollen zuverlässig übernommen

## 1.0.0

- Erste Version: Lagerübersicht, Einkaufsliste, Hersteller mit Logos
- Automatischer Abgleich von RFID-Rollen mit dem Lager
