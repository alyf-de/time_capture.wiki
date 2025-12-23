# Time Capture Settings (Zeiterfassungs-Einstellungen)
Im DocType **Time Capture Settings** sind mehrere Einstellungen zu treffen.

# Urlaube
Für die Urlaubskonfiguration müssen folgende DocTypes konfiguriert werden:

- **Leave Type**
- **Leave Policy**
- **Leave Period** (am besten für mehrere Jahre im Voraus -> Beispiel: Je Jahr eine Leave Period)
- **Holiday List** (am besten für mehrere Jahre im Voraus -> Beispiel: Eine **Holiday List** mit einer mehrjährigen Laufzeit)

# Feiertagslisten und Erwartete Arbeitsstunden

Dieser Artikel beantwortet folgende Frage:
**Wie erfasse ich Teilzeitkräfte (bspw. Werkstudenten)?**

Diese Frage lässt sich am besten mit zwei Beispielen beantworten.
> Grundannahme für die Beispiele: Der reguläre Betrieb findet von Montag bis Freitag statt.

## 1) Vertraglich festgelegte Tage
Beispiel: 
- Tanja arbeitet von Montag bis Donnerstag je 8h.
- Sie hat (vertraglich festgelegt!) jeden Freitag, Samstag und Sonntag frei.

Gewünschte Auswirkung auf ERPNext:
Freitags (zzgl. zu Sa + So) soll die **Zeiterfassung** nicht automatisch erstellt werden.

Lösung in ERPNext:

- Im DocType **Mitarbeiter** sollte Tanja eine **Feiertagsliste** zugeordnet bekommen, die jeden Freitag (zzgl. zu Sa + So) einen Feiertag beinhaltet. Die **Feiertagsliste** muss bei Ihnen ggfs. noch erstellt werden.
- Die erwartete tägliche Arbeitszeit beträgt 8h
<img width="1042" height="387" alt="image" src="https://github.com/user-attachments/assets/c58d7fc4-b918-4555-9409-b2743fcd3c64" />

## 2) Flexible Aufteilung
Beispiel:
- Torsten ist Werkstudent, der von Montag bis Freitag 20h Wochenstunden erbringen soll. 
- Wie er die Wochenstunden auf die Tage verteilt, ist nicht vertraglich geregelt.

Gewünschte Auswirkung auf ERPNext: 
Grundsätzlich wird an jedem Tag (außer an Feiertagen, Samstagen und Sonntagen) eine Arbeitszeit von 4h (20h / 5 Arbeitstage pro Woche) vom System erwartet.
Von Montag bis Freitag werden also **Zeiterfassungen** erstellt.

Lösung in ERPNext:
- Reguläre **Feiertagsliste** (mit Sa + So + Feiertage frei)
- Tägliche erwartete Arbeitszeit = 4h
<img width="1060" height="411" alt="Bildschirmfoto 2025-10-28 um 10 37 04" src="https://github.com/user-attachments/assets/a92eca9a-0bae-4c22-ad41-34f4b7dd5ad2" />

Hinweis zur Unterscheidung von Arbeitstagen und Nicht-Arbeitstagen:

Besonderheit: Torsten arbeitet zwei Mal pro Woche 7h und ein Mal 6h. Dadurch hat er folgende Bilanz: 
- an drei Tagen pro Woche sammelt er Überstunden: 2x 3h und 1x 2h
- an zwei Tagen arbeitet er nicht. Dadurch sammelt er Minusstunden: 2x 4h
- in Summe hat er also pro Woche +/- 0 Überstunden

Die Tage, an denen Torsten nicht arbeitet, können folgendermaßen behandelt werden:
- Es kann (auch im Voraus) eine **Zeiterfassung** mit 0h Arbeitszeit gebucht (indem _Einchecken_ und _Auschecken_ jeweils auf 0 Uhr bspw. gesetzt wird).
- Alternativ können auch **Abwesenheitsanträge** verwendet werden. Bei genehmigten **Abwesenheitsanträgen** wird gar keine **Zeiterfassung** mehr benötigt für den entsprechenden Zeitraum des **Abwesenheitsantrags**. Zu beachten: Der **Abwesenheitsantrag** muss mit einer **Abwesenheitsart** gestellt werden, bei der _Ist kompensatorisch_ aktiviert ist. Typischerweise heißt diese **Abwesenheitsart** "Überstundenabbau" o. ä. 

HINWEIS: **Abwesenheitsanträge** sind aufwändiger in diesem Anwendungsfall.

## Fazit
Die vertragliche Situation ist wichtig, um festzulegen, wann Mitarbeiter regulär frei haben und wann sie eher einen "Ausgleichstag" haben.

Auf die insgesamten SOLL-Stunden hat die Konfiguration auch eine Auswirkung: Tanja profitiert beispielsweise nicht vom Karfreitag, da der Freitag bei ihr ohnehin kein Arbeitstag ist. Torsten hingegen muss in der Karfreitags-Woche nur 16h arbeiten, da er am Freitag einen gültigen Feiertag hat (und somit seine durchschnittlichen 4h/Tag nicht erbringen muss).

Zur Umsetzung in ERPNext ist jeweils die Kombination aus _Feiertagsliste_ und _Erwartete Arbeitszeit_ relevant.