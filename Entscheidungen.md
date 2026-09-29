# Entscheidungen (Decision Log)

Hier haltet ihr fest, warum ihr bestimmte technische oder
organisatorische Entscheidungen getroffen habt.

Das hilft später nachzuvollziehen, warum etwas so umgesetzt wurde —
und verhindert, dass dieselbe Diskussion zweimal geführt wird.

| Datum | Entscheidung | Begründung | Verworfene Alternativen |
|---|---|---|---|
| 30.04. | Gruppenaufteilung | Gruppe 1 (UI & Toolbar): Interesse + Erfahrung VL UX <br> Gruppe 2 (Annotation & Datenbank): Annotations Probleme beheben & Ahnung von Datenbank <br> Gruppe 3 (WSI & Zoom) verschieden Bilddaten sind grundlegend für breitere Nutzung der App| - |
|30.04.| Einzelne Punkte beim Polygon selber setzen| Das bisherige Polygontool ist eher ein Tracetool wie ein Tool zum erstellen von Polygons. Die Punkte werden automatisch in sehr kleinen Abständen gesetzt, dass macht es schwierig vernünftige Polygons mit wenig ecken zu malen. z.B. sind Drei- und Vierecke mit großer Fläche nicht möglich| es so wie es ist belassen |
|30.04.| Punktool einführe| Wunsch eines Punkttools auf dem main-repository| - |
| 07.05.| Milestonenutzung als Sprintorganisation| damit man sieht welche Issues/ Ziele für einen Sprint sind| größere Überthemen als milestones|
|07.05.| Mehre Annotationen malen bevor man speichert| Um eine Annotation zu beenden muss man sie immer direkt speichern, dass unterbricht den Workflow und erschwert das Annotieren gleicher Strukturen. Deshalb soll es möglich sein Annotation zu beenden, ohne sie direkt speichern zu müssen.| - |
|07.05.| Annotationen außer Polygon werden mit Linksklick beendet| Jeder Punkt sollte mit dem gleichen Mausklick gemalt werden, da dies intuitiver ist. Da Polygone beliebig viele Punkte haben können, muss zum beenden ein anderes Signal gesendet werden wie beim setzten eines "normalen" Punktes| - |
|07.05.| Einklappbare und ablösbare Toolbar| Bisher verdeckt die Toolbar Teile vom Bild, damit auch darunter annotiert werden kann und für persönliche Präferenzen, soll man die Toolbar einklappen und bewegen können| - |
|11.06.| Redesign der Startseite und Toolbar| Wir fanden das bisherige Design nicht schön und der Text war schwer zu lesen. Zudem hat uns gestört, dass die Texte "neues Projekt erstellen" & "Projekt öffnen" keine Funktion hatten| - |
|20.06.| Enter zum Speichern der Annotationen| Mit dem Rechtsklick kann man bereits fertige Annotationen löschen, um diese Funktion nicht wieder zu überschreiben wurde sich für enter entschieden| Rechtsklick|
|02.07.| Vor- und Zurückfunktion mit Strg Y/Z und Pfeilknöpfen| Wenn man sich beim Annotieren vertut, muss man bisher die Annotation speichern und kann sie dann erst löschen. Mit der Zurückfunktion kann man das gerade Gezeichnete direkt rückgängig machen| - |
|15.07.| Lineal an den Rändern| Bessere Einschätzung der Größenrelation, in denen sich die Annotation bewegt | - |
|19.08.| Löschen von fertigen Annotationen wären dem Zeichnen mit esc| Bisher kann man Annotationen nur löschen wenn sie gespeichert sind oder in der gezeichnenten Reihenfolge rückgängig machen. Zudem wird die Löschenfunktion auch wären dem Zeichnen mit Rechtsklick aktiviert, was im weitern Verlauf zu Fehlern führt | - |
|19.08.| Einheitliches Zoomen ohne strg| Bei wsi kann man einfach so zoomen und bei normalen Bilder muss man zustätlich strg drücken| Zoomen mit strg|
|24.08.| Alle Annotationen auch mit Rechtsklick beenden| Das *delete* mit Rechtklick wären dem Zeichnen sorgt für Fehler, da man ein 'none'-objekt löscht. Damit das nicht ausversehen passiert, wird die Funktion mit *Annotationbeenden* überschrieben| - |
|22.09.| Einheitliches Verschieben von Bildern in Selectmodus ohne strg, sonst mit| Bei normalen Bildern kann man in Select einfach Linksklick gedrückt halten das Bild festhalten und verschieben, bei wsi muss man noch zusätzlich srtg drücken| Alles mit strg, alles ohne strg|
