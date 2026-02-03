## Mitarbeiter-Hooks und Validierungen

### Automatische Urlaubsrichtlinien-Zuweisung

Wenn Sie einen neuen Mitarbeiter anlegen, erstellt das System automatisch eine **Urlaubsrichtlinien-Zuweisung** (Leave Policy Assignment) für diesen Mitarbeiter.

**Voraussetzungen**:
- Der Mitarbeiter muss eine **Urlaubsrichtlinie** (*leave_policy*) zugewiesen haben (Pflichtfeld)
- Das System verwendet das aktuelle Urlaubsjahr (Leave Period) basierend auf dem Unternehmen des Mitarbeiters

**Automatische Erstellung**:
- Die **Urlaubsrichtlinien-Zuweisung** wird automatisch erstellt und gebucht
- Es werden **Urlaubszuweisungen** (Leave Allocations) für alle Urlaubstypen erstellt, die in der **Urlaubsrichtlinie** definiert sind

**Hinweis**: Nach der Erstellung wird eine Nachricht angezeigt, die zeigt:
- Welche Urlaubstypen erstellt wurden
- Welche Urlaubstypen nicht erstellt wurden (weil sie nicht in der **Urlaubsrichtlinie** enthalten sind)

### Änderung der Urlaubsrichtlinie

Wenn Sie die **Urlaubsrichtlinie** eines bestehenden Mitarbeiters ändern, erhalten Sie eine Hinweismeldung:

**Wichtig**: Die Änderung aktualisiert keine bestehenden **Urlaubszuweisungen** und erstellt auch keine neuen **Urlaubszuweisungen** für zukünftige Urlaubsperioden.

Dies bedeutet, dass Sie bei Bedarf manuell neue **Urlaubszuweisungen** erstellen müssen.

**Hinweis**: Eine Funktion zur automatischen Erstellung von **Urlaubszuweisungen** für neue Perioden ist geplant, aber noch nicht implementiert.

## Absence Plan (Abwesenheitsplan)

**Wofür wird der Abwesenheitsplan genutzt?**

Der Abwesenheitsplan ergänzt den **Urlaubsantrag (Leave Application)**. Er dient für **geplante Abwesenheiten**, die **nicht** als Urlaub verbucht werden sollen und für die trotzdem **keine Zeiterfassung** erforderlich ist – z. B. Berufsschule oder inoffizieller wöchentlich freier Tag. Für diese Tage muss der Mitarbeiter keine Arbeitszeiten erfassen; das System behandelt sie nach Freigabe wie freie Tage in der **Zeiterfassung** und in den Auswertungen.

Formularansicht:
<img width="1077" height="698" alt="image" src="https://github.com/user-attachments/assets/5554278f-eb31-4b75-9cea-6a4a810e758e" />

"Massen-Einfügen"-Dialog:
<img width="1081" height="924" alt="image" src="https://github.com/user-attachments/assets/724eb49a-3d06-4794-8108-9b146389d71a" />

**Ablauf in Kürze**

1. Anlegen: Mitarbeiter oder HR legt einen **Abwesenheitsplan** an (Mitarbeiter, Urlaubstyp, Leave Approver).
2. Termine: Einzelne Daten eintragen oder über "Massen einfügen"-Knopf einen Zeitraum (optional mit Wochentagsfilter) einfügen. Vergangene und heutige Daten werden automatisch entfernt.
3. Freigabe: Der _Urlaubsgenehmiger_ wird per E-Mail informiert, prüft den Plan und setzt den Status auf **Genehmigt** oder **Abgelehnt**.
4. Buchen: Nur mit Status „Genehmigt“ oder „Abgelehnt“ kann der Plan abgeschlossen werden. Der Mitarbeiter erhält eine E-Mail über das Ergebnis.

**Auswirkung in Zeiterfassung / Anwesenheit**

- Für Tage eines genehmigten **Abwesenheitsplans** muss keine **Zeiterfassung** erfasst werden.
- Das System erstellt für diese Tage automatisch einen Eintrag im DocType **Anwesenheit** (ggfs. mit entsprechenden Stundenabzug, bspw. bei Überstundenabbau).
- Diese Tage fließen in die Auswertungen der Überstunden ein; der hinterlegte Urlaubstyp wird berücksichtigt (z. B. bei Krankheitstagen).

**Wichtige Hinweise**

- Kein Urlaubskonto: Der **Abwesenheitsplan** erzeugt keine **Leave-Ledger-Einträge**. Das heißt: Das Abwesenheitskontingent wird nicht angepasst! Daher sollte kein Erholungsurlaub o.ä. verwendet werden. Der **Abwesenheitsplan** richtet sich eher an Duale Studenten oder Auszubildende.
- Stornierung: Ein gebuchter Plan kann nur storniert werden, wenn der erste Tag des Plans noch in der Zukunft liegt. Liegen (auch nur einige) Tage in der Vergangenheit, muss stattdessen der "Delete Future Dates"-Knopf genutzt werden, um zukünftige Termine aus dem Plan zu entfernen.
- Keine Dopplungen: Dieselben Daten dürfen für einen Mitarbeiter nicht in mehreren Abwesenheitsplänen vorkommen. Ansonsten wäre unterschiedliche Urlaubstypen für ein spezifisches Datum möglich.

**Unterschiede zum Urlaubsantrag**
- **Anwesenheit**-Eintrag wird nicht im Voraus erstellt, sondern erst an den jeweiligen Abwesenheitstagen.
- Vereinfachte Eingabe für mehrere Tage.
- Ein **Urlaubsantrag** überschreibt Einträge im DocType **Anwesenheit**. Dadurch kann bspw. bei **Abwesenheitsplan** mit wöchentlich frei = Freitag trotzdem ein **Urlaubsantrag** für eine Woche gestellt werden, der dann 5 Urlaubstage abzieht.