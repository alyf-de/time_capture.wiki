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

## **Absence Plan** (**Abwesenheitsplan**)
...
