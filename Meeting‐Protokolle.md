# Meeting-Protokolle

Bitte haltet nach jedem Meeting 
ein kurzes Protokoll fest. Das muss nicht perfekt sein,
aber es hilft dem ganzen Team nachzuvollziehen was besprochen wurde
und was als nächstes ansteht.

**Minimum pro Protokoll:**

- Was wurde besprochen?
- Welche Entscheidungen wurden getroffen?
- Was sind die nächsten Schritte — und wer macht was?

Protokolle können hier im Wiki oder auf Discord geführt werden,
solange sie für alle zugänglich und auffindbar sind.

Kommunikationsprobleme oder Unklarheiten bitte frühzeitig ansprechen —
meldet euch jederzeit bei uns.

---

## Vorlage

### Meeting — TT.MM.JJJJ

**Anwesend:** ...
**Besprochenes:** ...
**Entscheidungen:** ...
**Nächste Schritte:** ...

---

## Protokolle

### Meeting — 16.04.2026

**Anwesend:** Alle (6 Studierende + Betreuung)
**Besprochenes:** 
- Vorstellung der Betreuung & Studenten.
- Vorstellung des Projekts: Medical Annotation Framework — ein Tool zur 
  Annotation histopathologischer Bilder für Forschung und KI-Modellierung.
- Überblick über bekannte Probleme.

**Entscheidungen:** 
- Kommunikation läuft über Discord.
- Entwicklung über GitHub.

**Nächste Schritte:** 
- Discord beitreten und Namen auf Vollnamen ändern.
- GitHub-Username an Betreuung schicken. 
- Präsentation und Code durchschauen.
- Überlegen woran man arbeiten möchte.


### Meeting — 30.04.2026

**Anwesend:** Alle 6 Studierende
**Besprochenes:** 
- Decision Log -> Gruppeneinteilung begründet
- Definition of Done
- Sprint-Ziel: Backlog abarbeiten

**Entscheidungen:** 
- Gruppenaufteilung und Issues ausgewählt
- Project Board angelegt
- Review: von einer Person aus der eigenen Gruppe und mind. 1 weitere/r aus der anderen Gruppe
- Product Owner: Stiven
- Scrum Master: David

**Nächste Schritte:**
- Am 1. Sprint arbeiten
- Projekt besser kennenlernen
- Herausfinden wie viel man in einem Sprint schaffen kann


### Meeting — 07.05.2026
durchgeführt von David als Scrum-Master

**Anwesend:** 
Alle 6 Mitarbeiter + Anabel

**Besprochenes:** zu Sprint 1
- Review(25min): Vorstellen der bearbeiteten [Issues](https://github.com/cgtuebingen/MedicalAnnotationFramework_SoSe2026/issues?q=is%3Aissue%20milestone%3A%22Sprint%201%22)
- Retrospective(10min): MediaViewingWidgets, WSI, Zoom
- Planning(25min): UX links und rechtsklick funktionsweise, PopUp Benennung, Polygon zurück, Präferenzen. Aufgabenverteilung für nächsten Sprint

**Entscheidungen:** 
- UX: Mit Linksklick(lk) Annotation machen (z.B. 2x lk für Rechteck, der nächste lk startet neues Rechteck) und Rechtsklick(rk) beendet Annotation (z.B.2x lk für Rechteck, dann rk damit sich PopUp zur Benennung öffnet) oder schließt Polygon ab.
- Clara nächster Scrum Master

**Nächste Schritte:**
- Tobias: Punktannotation korrigieren
- Clara: Zoom Level Modular für alle Bilder, Begrenzung von Canvas Bewegung?
- Diksheetha: PopUp, UX links/rechts Klick
- Anouk: Move Toolbar, Issue erstellen für WSL Fehler
- Stiven: Zoombegrenzung fertig, Zoomgeschw. (auch als Einstellung)
- David: Settings unter Windows (Schriftfarben)

### Meeting — 11.06.2026
Clara als Scrum Master

**Anwesend:** 
Alle 6 Mitarbeiter + Anabel + Kollege

**Besprochenes:** zu Sprint 2
- Review: Vorstellen der bearbeiteten [Issues](https://github.com/cgtuebingen/MedicalAnnotationFramework_SoSe2026/issues?q=is%3Aissue%20milestone%3A%22Sprint%202%22)
- Retrospective: Tests, openslide installation
- Planning: Aufgabenverteilung für den nächsten Sprint, in Zukunft gößere Aufgaben angehen? (z.B. Genexpression anfangen, WSI Annotations vergrößerbar, Visualisierung tumor/ normales tissue Patientendaten)

**Entscheidungen:** 
- Diksheetha nächster Scrum Master

**Nächste Schritte:**
- Tobias: Punktannotation korrigieren
- Clara: Icons, Welcome screen, toolbar neu gestalten ("draw" weglassen)
- Diksheetha: PopUp label für links/rechts Klick
- Anouk: Lesbarkeit von UI Texten -> Schriftgrößen einstellbar machen
- Stiven: Dateienupload
- David: Kreistool beschränken auf Bildgröße

### Meeting — 18.06.2026
Diksheetha als Scrum Master

**Anwesend:** 
Alle 6 Mitarbeiter + Anabel

**Besprochenes:** zu Sprint 3
- Review: Vorstellen der bearbeiteten [Issues](https://github.com/cgtuebingen/MedicalAnnotationFramework_SoSe2026/issues?q=is%3Aissue%20milestone%3A%22Sprint%203%22)
- Retrospective: Früher anfangen und Ziel setzen was man in einer Woche geschafft haben sollte. Deshalb updates zwischen den sprints -> Kommunikation verbessern. 
- Planning: Mit Camelyon16 vertraut machen und die noch ausstehenden Aufgaben vom letzten Sprint fertig bearbeiten.

**Nächste Schritte:**
- Tobias: 2 Klicks für Polygon und Punkt Tool fixen
- Clara: Logo und Welcome screen verbessern -> Inkscape
- Diksheetha: Doppelklick für Label ändern & Annotation bei WSI Zoomen stabil halten
- Anouk: Schriftgrößen fertig bearbeiten, 
- Stiven: Camelyon16 research
- David: Einlesen und overlayen, xml datei annotation laden 

**Entscheidungen:** 
- Anouk als nächster Scrum Master
- 25.06. Treffen unter Studenten

### Meeting — 02.07.2026
Anouk als Scrum Master

**Anwesend:** 
Alle 6 Mitarbeiter + Anabel + Kollege

**Besprochenes:** zu Sprint 4
- Review: Vorstellen der bearbeiteten [Issues](https://github.com/cgtuebingen/MedicalAnnotationFramework_SoSe2026/issues?q=is%3Aissue%20milestone%3A%22Sprint%204%22)
- Retrospective: zusätzliches Meeting nach einer Woche war gut für den Überblick und schnelleres Feedback -> weiter beibehalten, die Reviews sind im Moment noch etwas spät -> zeitiger reviewen
- Planning: Aufgabenverteilung für den nächsten Sprint - Einarbeitung in Genexpression und die Aufgaben vom letzten Sprint fertig machen

**Entscheidungen:** 
- Stiven als nächster Scrum Master
- 09.07. Treffen unter Studenten

**Nächste Schritte:**
- Tobias: Punkt Tool fixen und Speicherproblem bei den Einstellung
- Clara: Logo und Welcome Screen neu gestalten und Darkmode Kontraste fixen
- Diksheetha: Annotation stabil halten nochmal testen und mergen, Zurück und Vorwärtsfunktion
- Anouk: Toolbargröße anpassen und Lineal an den Seiten hinzufügen
- Stiven: Camelyon16 weiter bearbeiten 
- David: in Genexpression Extension einlesen

### Zwischenmeeting — 09.07.2026


**Anwesend:** 
Alle 6 Mitarbeiter

**Besprochenes:** zu Sprint 4
- aktueller Stand zu den zu bearbeiteten Issues
- Sprintboard organisieren -> jeder muss darauf achten, Issues/PRs mit korrektem Sprint zu verlinken
- bei tif datei Fehlermeldung + ABsturz ? 
- toolbar anzeige bzw. wie verhält sich alles bei Fenstergrößenanpassung

**Entscheidungen:** 
- bei welcome screen: durch click datei öffnen
- zurück / vor ein button (auch über tastenkombi)
- rechtes Seitenpanel anpassbar machen/ verändern mglw in Zukunft
- allg ziel? → Genexpression
- Löschen der Datei möglich machen mit popup

**Nächste Schritte:**
weiterhin die tasks für den aktuellen Sprint bearbeiten

### Meeting — 16.07.2026

Stiven als Scrum Master

**Anwesend:** Alle 6 Mitarbeiter + Anabel + Kollege

**Besprochenes:** zu Sprint 5

* Review: Vorstellen der bearbeiteten Issues
* Retrospective: zusätzliches Meeting nach einer Woche war gut für den Überblick
* Planning: Aufgabenverteilung für den nächsten Sprint - Einarbeitung in Genexpression und die Aufgaben vom letzten Sprint fertig machen

**Entscheidungen:**

* Tobias als nächster Scrum Master
* 23.07. Treffen unter Studenten

**Nächste Schritte:**

* Tobias: Punkt Tool fixen und Speicherproblem bei den Einstellung Mouse start punkt
* Clara: Darkmode Kontraste fixen und WSI files in eigen liste anzeigen
* Diksheetha: Annotation stabil halten bei WSI
* Anouk: Lineal an den Seiten hinzufügen und Schriftart
* Stiven: Camelyon16 weiter bearbeiten
* David: in Genexpression Extension einlesen

### Zwischenmeeting — 23.07.2026

**Anwesend:** Alle Mitarbeiter ohne Anouk

**Besprochenes:** zu Sprint 5

* aktueller Stand zu den zu bearbeiteten Issues

**Nächste Schritte:** weiterhin die tasks für den aktuellen Sprint bearbeiten

### Meeting — 30.07.2026

**Anwesend:** Alle Mitarbeitenden (David per Telefon) + Anabel & Kollege
**Besprochenes:** zu Sprint 6
- Review: Vorstellung der bearbeiteten [issues](https://github.com/cgtuebingen/MedicalAnnotationFramework_SoSe2026/issues?q=is%3Aissue%20milestone%3A"Sprint%206")
- Retrospective: Jeder hat einen Aspekt genannt der beim Bearbeiten gut lief un einer der nicht so gut lief

**Entscheidungen:** 
- Finale Version: alle noch offenen Problem fertig machen
- Präsentationsvorbereitung: nochmal ein Treffen zur weiter Planung 

**Nächste Schritte:** 
- angefangene Aufgaben vom letzten Sprint fertig machen
- Clara: Zoom für Wsi und Bilder einheitlich, vor und zurück-Knöpfe erstellen
- Präsentation vorbereiten


### **Meeting — 11.08.2026**

**Anwesend:** Alle Mitarbeitenden außer David und Diksheetha

**Besprochenes:** 
- Vorstellen der aktuell bearbeiteten Issues
- offene Aufgaben:
    - Aktualisierung von Readme & Wiki
    - Genexpression hinzufügen
    - Fertigstellung der Laufenden Issues
    - wird im nächsten Meeting konkretisiert
- Start der Präsentationsplanung
    - Liste mit allen implementierten Features erstellen
    - Auswahl der Features (nächstes Meeting)

**Entscheidungen:**
- nächstes Meeting: 19.08.2026, 19 Uhr
- Update von David und Diksheetha auf Discord einholen
- Feature-Liste: jede Person erstellt eine Übersicht mit hinzugefügten Features

**Nächste Schritte:**
- Tobias: Architekur und Codebase im Wiki aktualisieren
- Clara: einheitliches Zoomverhalten für WSI und Bilder fertigstellen
- Anouk: Lineal an den Seiten fertigstellen
- Stiven: Unterstützung für Punkt an Mauszeiger (branch: 2Klicks_56), Camelyon16 weiter bearbeiten
- David & Diksheetha: Update auf Discord senden


### **Meeting — 19.08.2026**

**Anwesend:** Alle Mitarbeitenden außer Clara

**Besprochenes:**

- Vorstellen der aktuell bearbeiteten Issues
- offene Aufgaben:
    - Cancelling of Annotations (Expl. esc button, during drawing)
    - Ubuntu issue → wer kann es testen?
- Präsentationsplanung
    - Liste mit allen Bugfixes erstellen
    - implementierte Features sind im Wiki unter [Entscheidungen](https://github.com/cgtuebingen/MedicalAnnotationFramework_SoSe2026/wiki/Entscheidungen) eingetragen
- Toolbar Positionierung: überschneidet sich mit dem Lineal - ist das gewünscht oder soll sie daneben platziert werden?
- Zoomverhalten: einheitliches Verhalten mit strg oder ohne?

**Entscheidungen:**

- nächstes Meeting: 24.08.2026, 19 Uhr
- Präsentationsvorbereitung: gemeinsamer Ordner für Dokumente
- Bugfix-Liste: jede Person trägt ihre Fixes in das geteilte Dokument ein
- Toolbar Positionierung: Überschneidung mit Lineal ist in Ordnung, da sie sonst mehr vom Bild verdecken würde, außerdem ist sie verschiebbar
- Zoomverhalten: Zoom **ohne strg**

**Nächste Schritte:**

- Tobias: Architekur und Codebase im Wiki aktualisieren
- Clara: einheitliches Zoomverhalten für WSI und Bilder fertigstellen → ohne strg
- Anouk: Lineal fertigstellen & mergen,  offene UI Issues bearbeiten
- David & Stiven: Genexpressionen weiter bearbeiten
- Diksheetha: Cancelling of Annotations mit esc


### **Meeting — 24.08.2026**

**Anwesend:** Alle Mitarbeitenden

**Besprochenes:**
- aktueller Stand

**Entscheidungen:**
- nächstes Meeting: 03.09.2026, 19 Uhr

**Nächste Schritte:**

- Tobias: Architekur im Wiki aktualisieren
- Clara: fix panning + darkmode rework
- Anouk: manual UI testing + py tests überarbeiten, Ubuntu/Linux Issue
- David: Genexpression + Architektur im Wiki
- Stiven: neuen Reiter für Genexpression in Sidebar
- Diksheetha:  alle tools mit rechtsklick beenden um keine Probleme zu haben → links und rechts klick möglich


### **Meeting — 03.09.2026**

**Anwesend:** Alle Mitarbeitenden außer Stiven

**Besprochenes:**

- aktueller Stand
- Präsentationsvorbereitung
- noch ausstehend: Zoom bei Genexpressionen & Canvas begrenzen (bei WSI)

**Entscheidungen:**

- nächstes Meeting: 09.09.2026, 19 Uhr
- Readme wird zum Schluss überarbeitet (Bilder, neue Funktionen etc.)

**Nächste Schritte:**

- Tobias & Diksheetha: Präsentationsstruktur
- Clara: darkmode rework
- Anouk: manual UI testing & py tests überarbeiten, Lineal im Darkmode
- David: Genexpression & erstellen von UI Issue (Pop Up Fenster für Skalierungsauswahl)


### **Meeting — 09.09.2026**

**Anwesend:** Alle Mitarbeitenden 

**Besprochenes:**

- aktueller Stand
- Präsentationsvorbereitung

**Entscheidungen:**

- nächstes Meeting: 17.09.2026, 17:30 Uhr
- Meeting vor Ort: 22.09., 16:30 Uhr

**Nächste Schritte:**

- Tobias: Präsentation Key Features
- Diksheetha: Timeline für Issues erstellen, Tooltip bei Annotationen verbessern
- Clara: Präsentation Logo und Farbe, Raumbuchung für 22.09.
- Anouk: UI Tests, Präsentation Learnings, Tools & Team
- David: Genexpression
- Stiven: Pop Up Issue


### **Meeting — 17.09.2026**

**Anwesend:** Alle Mitarbeitenden 

**Besprochenes:**

- aktueller Stand
- Präsentation um eine Woche verschieben
- Präsentationsvorbereitung
    - jedes Team: was waren die Aufgaben (allgemein) und ein paar Sachen genauer erklären
- Linux Fehlermeldung + Lösung

**Entscheidungen:**

- nächstes Meeting vor Ort: 22.09., 16:30 Uhr

**Nächste Schritte:**

- Tobias: Präsentation Future Outlook
- Diksheetha: Annotationen verschieben sich nach speichern und neu öffnen des Projekts → fix
- Clara: Clamping für Canvas
- Anouk: Ubuntu/Linux Issue (Installationsbeschreibung im Readme anpassen)
- David: Genexpression Zoom
- Stiven: Genexpression Pop Up


### **Meeting — 22.09.2026**

**Anwesend:** Alle Mitarbeitenden 

**Besprochenes:**

- aktueller Stand
- Präsentation: Aufteilung

**Entscheidungen:**

- nächstes Meeting vor Ort: 29.09., 17:30 Uhr

**Nächste Schritte:**

- Tobias: Settings lassen sich nicht öffnen → fix
- Diksheetha: Annotationen verschieben sich nach speichern und neu öffnen des Projekts → fix
- Clara: Panning ohne STRG, Raumbuchung
- Anouk: Wiki (Protokolle hochladen), Readme (Bilder hochladen), Präsentation
- David & Stiven: Genexpression


### **Meeting — 29.09.2026**

**Anwesend:** Alle Mitarbeitenden 

**Besprochenes:**

- aktueller Stand
- Präsentationsstruktur
- Wiki → Entscheidungen ergänzt

**Entscheidungen:**

- nächstes Meeting vor Ort: 30.09., 17 Uhr

**Nächste Schritte:**

- Tobias: Readme → Schreibfehler im 3. Bild korrigieren (”Suspisous” → “Suspicious”)
- Clara & Anouk: Panning bugfix
- David & Stiven: Genexpression, Genexpression bei Readme Usage ergänzen


### **Meeting — 30.09.2026**

**Anwesend:** Alle Mitarbeitenden 

**Besprochenes:**

- aktueller Stand
- Präsentation
- Genexpression & Panning gemerged