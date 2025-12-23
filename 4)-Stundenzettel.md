# Stundenzettel

## Stundenzettel-Erstellung

### Automatische Erstellung bei Submission

Wenn Sie eine **Zeiterfassung** einreichen, erstellt das System automatisch für jeden Eintrag im **Zeiterfassungsprotokoll** einen **Stundenzettel**. Ein **Stundenzettel** wird nur erstellt, wenn der Eintrag eine Dauer hat und einem Projekt zugeordnet ist.

### Rundung auf 5-Minuten-Intervalle

Die gebuchte Zeit wird automatisch auf 5-Minuten-Intervalle aufgerundet (z.B. 7 Minuten → 10 Minuten, 23 Minuten → 25 Minuten, 58 Minuten → 60 Minuten).

### Behandlung von abrechenbaren Vorgängen

Wenn ein **Vorgang** das Feld *Hourly Billed* aktiviert hat, werden die Stunden als abrechenbar markiert. Im **Stundenzettel** wird *Abrechenbare Stunden* (*billing_hours*) bei abrechenbaren Vorgängen auf die gebuchten Stunden gesetzt, bei nicht-abrechenbaren Vorgängen auf 0. Die tatsächlichen gebuchten Stunden (*hours*) werden immer erfasst.

### Verknüpfung mit Projekten und Vorgängen

Jeder **Stundenzettel** wird automatisch mit Projekt, Vorgang, Kunde (vom Projekt übernommen), Aktivitätstyp (aus **Zeiterfassungseinstellungen**), Beschreibung (Notiz aus dem **Zeiterfassungsprotokoll**) und Datum befüllt. Zusätzlich wird eine Verknüpfung zur ursprünglichen **Zeiterfassung** gespeichert.

### Buchung der Stundenzettel

Standardmäßig werden **Stundenzettel** automatisch gebucht, wenn die **Zeiterfassung** eingereicht wird. In **Zeiterfassungseinstellungen** unter *Stundenzettel sofort buchen* können Sie steuern, ob **Stundenzettel** automatisch gebucht oder als Entwürfe gespeichert werden.

**Hinweis**: Die Abrechnungssätze werden standardmäßig auf 0 gesetzt und müssen bei Bedarf manuell angepasst werden.