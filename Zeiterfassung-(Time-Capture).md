## Workflow der Zeiterfassung

### Automatische Erstellung

Das System erstellt täglich automatisch ein **Zeiterfassung**-Dokument für jeden aktiven Mitarbeiter. Dies geschieht für Arbeitstage, die nicht als Feiertag markiert sind und für die noch keine **Anwesenheit** existiert.

GRUND: Dadurch wird sichergestellt, dass die Zeiterfassung nicht vergessen wird. Da Mitarbeiter die **Zeiterfassung** nicht löschen dürfen, gelten alle nicht gebuchten **Zeiterfassungen** als ausstehend.

### Bearbeitung einer Zeiterfassung

Die Formularansicht der **Zeiterfassung** sieht ungefähr so aus:
<img width="1042" height="669" alt="image" src="https://github.com/user-attachments/assets/ae78c6e7-0660-4833-b75f-d513f0229469" />

Das System berechnet automatisch:
- *Verpflichtende Pause*: Gesetzlich vorgeschriebene Pausenzeit
- *Pause*: Verwendet wird Ihre angegebene Pause oder die Pflichtpause
- *Arbeitszeit*: Tatsächliche Arbeitszeit (Auschecken minus Einchecken minus Pause)
- *Nicht zugewiesene Zeit*: Noch nicht auf Projekte gebuchte Zeit

### Validierung vor dem Speichern

Vor dem Speichern prüft das System:

- **Duplikatsprüfung**: Es darf nicht bereits eine andere **Zeiterfassung** für denselben Tag und denselben Mitarbeiter existieren
- **Projekt-Vorgang-Zuordnung**: Jeder Vorgang muss zum angegebenen Projekt gehören
- **Notizen**: Jede Zeitbuchung muss eine Notiz mit mindestens 5 Zeichen enthalten
- **Vollständige Buchung**: Die gesamte Arbeitszeit muss auf Projekte gebucht sein (*Nicht zugewiesene Zeit* muss "0:00" sein)

### Submission (Buchen)

Beim Buchen einer **Zeiterfassung**:

1. **Deadline-Prüfung**: Standardmäßig können Sie Zeiterfassungen nur innerhalb von 7 Tagen nach dem Erfassungsdatum einreichen. System Manager, Accountants und Leave Approver können diese Einschränkung umgehen.
-> Motivation: Vorgesetzte behalten Kontrolle darüber, welche **Zeiterfassungen** nachträglich gebucht werden, da es Auswirkungen auf das Controlling und Rechnungsstellung hat.

2. **Budget-Prüfung**: Für jeden Vorgang wird geprüft, ob noch Budget vorhanden ist. Wenn das Budget überschritten wurde, können Sie die Zeiterfassung nicht einreichen.

> Vor dem Einreichen wird für jeden Vorgang geprüft, ob noch Budget vorhanden ist. Die Berechnung erfolgt folgendermaßen:
> - **Erwartete Zeit** (Expected Time) des Vorgangs minus **Tatsächliche Zeit** (Actual Time)
> - Wenn die gebuchte Zeit das verbleibende Budget überschreitet, können Sie die Zeiterfassung nicht einreichen
> **Hinweis**: Vorgänge ohne Budget (Expected Time = 0) werden nicht geprüft.

3. **Automatische Erstellung**:
   - Ein **Anwesenheit**-Dokument wird erstellt oder aktualisiert
   - Für jeden **Zeiterfassungsprotokoll**-Eintrag wird ein **Stundenzettel** erstellt

## Pflichtpausen

### Funktionsweise

Das System kann automatisch gesetzlich vorgeschriebene Pausen berechnen. Diese Funktion wird in **Zeiterfassungseinstellungen** konfiguriert.

### Konfiguration

In **Zeiterfassungseinstellungen** können Sie unter *Verpflichtende Pausen erzwingen* die automatische Berechnung aktivieren. Anschließend definieren Sie Schwellenwerte:

- **Verpflichtende Pausen**: Für volljährige Mitarbeiter
- **Verpflichtende Pausen (Minderjährige)**: Für minderjährige Mitarbeiter

Für jeden Schwellenwert geben Sie an:
- *Arbeitszeit (Größer als)*: Ab welcher Arbeitszeit die Pause gilt
- *Zusätzliche Pause*: Wie viel zusätzliche Pausenzeit erforderlich ist

### Beispiel (aktuelle (23.12.2025) Gesetzgebung)

Wenn Sie für Volljährige definieren:
- Ab 6 Stunden: 30 Minuten Pause
- Ab 9 Stunden: weitere 15 Minuten Pause

Dann erhält ein Mitarbeiter mit 10 Stunden Arbeitszeit automatisch 45 Minuten Pflichtpause.

### Verwendung in Zeiterfassung

- Wenn Sie keine Pause angeben (*Angegebene Pause*), wird automatisch die berechnete Pflichtpause verwendet
- Wenn Sie eine Pause angeben, die länger als die Pflichtpause ist, wird Ihre angegebene Pause verwendet

## Erinnerungssystem

### Aktivierung

Das Erinnerungssystem kann in **Zeiterfassungseinstellungen** unter *Erinnerungen aktivieren* aktiviert werden.

### Konfiguration

#### Frequenz

Sie können zwischen verschiedenen Frequenzen wählen:

- **Daily**: Täglich
- **Weekly**: Wöchentlich an einem bestimmten Wochentag (konfigurierbar unter *Benachrichtigungswochentag*)
- **Monthly**: Monatlich an einem bestimmten Tag (1-28, konfigurierbar unter *Benachrichtigungstag des Monats*) oder am letzten Tag des Monats
- **Every X Days**: Alle X Tage (z.B. alle 3 Tage, konfigurierbar unter *Benachrichtigungsintervall (in Tagen)*)

#### Mindestalter der Entwürfe

Unter *Mindestalter für Entwürfe (Tage)* können Sie festlegen, dass nur Entwürfe berücksichtigt werden, die älter als eine bestimmte Anzahl von Tagen sind. Setzen Sie den Wert auf "0", um alle Entwürfe unabhängig vom Datum zu berücksichtigen.

#### E-Mail-Empfänger

- Mitarbeiter mit verknüpftem Benutzer erhalten die E-Mail an ihre Benutzer-E-Mail-Adresse
- Für Mitarbeiter ohne verknüpften Benutzer wird die E-Mail an die unter *Standard-E-Mail-Empfänger* angegebene Adresse gesendet

### E-Mail-Inhalt

Die E-Mail enthält eine Liste aller ungebuchten **Zeiterfassung**-Dokumente des Mitarbeiters mit Datum und Status.

## Weitere DocTypes
Aus der gebuchten **Zeiterfassung** werden folgende DocTypes erzeugt:

- Ein oder mehrere **Stundenzettel**
- Eine **Anwesenheit**