# # Architektur & Codebase

> Wird von den Studenten in Sprint 1 erarbeitet und hier dokumentiert.

## Überblick

Die App ist in Python mit PyQt6 gebaut und besteht aus folgenden Hauptkomponenten:

| Komponente | Ordner | Beschreibung |
|---|---|---|
| Hauptfenster | `taplt/ui` | ... |
| ImageViewer / Canvas | `taplt/media_viewing-widgets/widgets` | ... |
| Annotation-Logik | `taplt/ui` | ... |
| Datenbank (SQLite) | `taplt/utils` | ... |
| WSI / OpenSlide | `taplt/media_viewing-widgets/widgets` | ... |

## Wie starte ich die App?

Siehe [README](https://github.com/cgtuebingen/MedicalAnnotationFramework_SoSe2026/blob/main/README.md).

## Bekannte Probleme beim Einstieg

- Neues Projekt anlegen ist noch nicht vollständig implementiert → Beispielprojekt nutzen
- Annotations passen sich in WSI beim Zoomen noch nicht an
- Labels können aktuell nur beim Anlegen eines Projekts definiert werden