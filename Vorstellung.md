## Motivation
* Anforderung aus Projekt - BPMN
* Modernere Technologien: Gradle, Kotlin => maven plugin
* Zusammenarbeit außerhalb des ITZBund-Kontextes und über PAs/BAs hinweg

## Vision 
Was wollen wir erreichen?
Automatische (während des CI) und aktuelle externe Dokumentation in verschiedenen Ausgabeformaten (HTML) eines BPMN-Modells.

Warum benötigt man so etwas?
* Aussage - BPMN-Modelle sind doch selbsterklärend. Analogie zu JavaDoc: Was man nicht sieht, ist warum der Code etwas tut. (umschreiben)
* Im BPMN-Modell ist vieles versteckt (z.B. Properties-Panel) und kann durch eine Doku sichtbarer werden.

## Technisch
Gradle-Kotlin-Projekt welches im ersten Schritt ein Maven-Plugin erzeugt. 
Maven deshalb, weil wir es im ITZBund-Kontext einsetzen wollen und wir dort Maven einsetzen.
