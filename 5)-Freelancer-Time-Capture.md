# Freelancer Zeiterfassung

## Erstellung und Konfiguration von Freelancern

### Freelancer erstellen

Um einen neuen Freelancer im System anzulegen, verwenden Sie den DocType **Freelancer erstellen**. Dieser erstellt automatisch:
<img width="1291" height="496" alt="image" src="https://github.com/user-attachments/assets/dbc7bcd0-1ca0-479a-9864-4825fe315f95" />

- Ein neues Benutzerkonto mit der "Freelancer"-Rolle
- Eine Sperrung aller Module außer **Zeiterfassung** für diesen Benutzer
- Ein Standard-Workspace "Freelancer" für den Benutzer
- Eine Benutzerberechtigung, damit der Freelancer auf sein eigenes Benutzerkonto zugreifen kann

**Hinweis**: Nach der Erstellung können Sie den Benutzer in der Benutzerliste überprüfen.

## Freelancer Zeiterfassung
<img width="1291" height="407" alt="image" src="https://github.com/user-attachments/assets/98fccbd4-5bb5-4f21-ad23-dcc6dafdaa03" />

### Unterschiede zu Mitarbeiter-Zeiterfassung

Die **Freelancer Zeiterfassung** funktioniert ähnlich wie die **Zeiterfassung** für Mitarbeiter, hat aber folgende Unterschiede:

- **Benutzer statt Mitarbeiter**: Anstelle eines Mitarbeiters wird ein Benutzer zugeordnet
- **Keine Pausenberechnung**: Es gibt keine automatische Berechnung von Pflichtpausen
- **Keine Anwesenheit**: Es wird keine **Anwesenheit** erstellt oder aktualisiert
- **Keine automatische Erstellung**: Freelancer-Zeiterfassungen werden nicht täglich automatisch erstellt
- **Vereinfachte Felder**: Es gibt keine Felder für Pausen, Arbeitszeit oder nicht zugewiesene Zeit

### Rollenprüfung

Beim Erstellen oder Bearbeiten einer **Freelancer Zeiterfassung** prüft das System, ob der ausgewählte Benutzer die "Freelancer"-Rolle hat. Wenn der Benutzer diese Rolle nicht besitzt, erhalten Sie eine Fehlermeldung und können die Zeiterfassung nicht speichern.

**Hinweis**: Nur Benutzer mit der "Freelancer"-Rolle können **Freelancer Zeiterfassung**-Dokumente erstellen und bearbeiten.

### Integration in Stundenzettel

Bei der Einreichung einer **Freelancer Zeiterfassung** werden **Stundenzettel** erstellt, ähnlich wie bei Mitarbeiter-Zeiterfassungen. Die Unterschiede:

- **Freelancer-Benutzer** (*freelancer_user*): Anstelle eines Mitarbeiters wird der Freelancer-Benutzer gespeichert
- **Freelancer Zeiterfassung** (*freelancer_time_capture*): Verknüpfung zur ursprünglichen **Freelancer Zeiterfassung**
- **Aktivitätstyp**: Verwendet wird der Standard-Freelancer-Aktivitätstyp aus **Zeiterfassungseinstellungen**

**Empfehlung**: Verwenden Sie einen Aktivitätstyp mit Kostensatz = 0 und weisen Sie die Eingangsrechnung vom Freelancer den jeweiligen Projekten zu.

### Validierungen

Die **Freelancer Zeiterfassung** verwendet die gleichen Validierungen wie die Mitarbeiter-Zeiterfassung:

- Duplikatsprüfung (gleicher Tag, gleicher Benutzer)
- Projekt-Vorgang-Zuordnung
- Budget-Validierung für Vorgänge
- Mindestlänge für Notizen (5 Zeichen)

