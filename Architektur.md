# Architektur & Codebase

> Wird von den Studenten in Sprint 1 erarbeitet und hier dokumentiert.

## Überblick

Die App ist in Python mit PyQt6 gebaut und besteht aus folgenden Hauptkomponenten:

| Komponente | Ordner | Beschreibung |
|---|---|---|
| Hauptfenster | `taplt/ui` | Das Hauptfenster(LabelingMainWindow) als _QMainWindow_ bietet die Basis für alle Visuellen Elemente. Hier sind File_display, Menubar, SeitenMenu verankert. Die Funktionen der einzelnen "Parteien" werden durch die Main Logik untereinander und mit der Datenbank verbunden. Über das Hauptfenster wird auch die Toolbar festgelegt und FileDialogs aufgerufen|
| ImageViewer / Canvas | `taplt/media_viewing-widgets/widgets` | Klasse mit allen Funktionen, die für ein Image wichtig sind |
| Annotation-Logik | `taplt/ui` | Ermöglicht es verschiedene Annotationen zu erstellen und zu speichern |
| Datenbank (SQLite) | `taplt/utils` | Kreiert Datenbank für neue Projekte  und gewährt Zugriff  auf die Datenbanken bereits vorhandener Projekte|
| WSI / OpenSlide | `taplt/media_viewing-widgets/widgets` | Klasse mit allen Funktionen, die für ein WSI wichtig sind |

## Wie starte ich die App?

Siehe [README](https://github.com/cgtuebingen/MedicalAnnotationFramework_SoSe2026/blob/main/README.md).

## Bekannte Probleme beim Einstieg

- Neues Projekt anlegen ist noch nicht vollständig implementiert → Beispielprojekt nutzen
- Annotations passen sich in WSI beim Zoomen noch nicht an
- Labels können aktuell nur beim Anlegen eines Projekts definiert werden