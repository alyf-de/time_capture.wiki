## Übersicht

- Je Tag (außer an Feiertagen bzw. wöchentlich freie Tage, Bsp.: Wochenende) wird eine **Anwesenheit** erstellt (auch bei Urlaubstagen)
- Jeder Tag erhält eine Gleitzeit (Beispiel: 0h bei Urlaubstagen, Minusstunden bei Überstundenabbau oder Plus-/Minusstunden bei Anwesenheitstagen – je nachdem.)
- Die **Anwesenheiten** dienen somit der reinen **Arbeitszeiterfassung** – ohne Berücksichtigung der Projektzeiten.

## Integration mit Anwesenheit

### Automatische Erstellung und Aktualisierung

Wenn Sie eine **Zeiterfassung** einreichen, erstellt oder aktualisiert das System automatisch ein **Anwesenheit**-Dokument für denselben Tag und denselben Mitarbeiter.

- **Neue Anwesenheit**: Wenn noch keine **Anwesenheit** für diesen Tag existiert, wird eine neue erstellt und automatisch gebucht
- **Bestehende Anwesenheit**: Wenn bereits eine **Anwesenheit** existiert (z.B. wurde zuvor als "Abwesend" oder "Krank" erstellt), wird diese aktualisiert

Die **Anwesenheit** wird mit folgenden Informationen befüllt:
- *Arbeitsstunden*: Aus der **Zeiterfassung** übernommen
- *Zeiterfassung*: Verknüpfung zur ursprünglichen **Zeiterfassung**
- *Erwartete Arbeitsstunden*: Basierend auf den konfigurierten erwarteten Arbeitszeiten des Mitarbeiters
- *Gleitzeit*: Berechnet als Differenz zwischen tatsächlichen und erwarteten Arbeitsstunden
- *Status*: Automatisch bestimmt (siehe unten)

### Berechnung der Stunden

Das System berechnet automatisch drei wichtige Werte für jede **Anwesenheit**:

1. **Arbeitsstunden** (*working_hours*): Die tatsächlich geleisteten Arbeitsstunden aus der **Zeiterfassung**

2. **Erwartete Arbeitsstunden** (*expected_working_hours*): Die für diesen Tag erwarteten Arbeitsstunden basierend auf:
   - Den konfigurierten erwarteten Arbeitszeiten des Mitarbeiters
   - Dem Gültigkeitsdatum der jeweiligen Konfiguration

3. **Gleitzeit** (*flexitime*): Die Differenz zwischen tatsächlichen und erwarteten Arbeitsstunden
   - Positive Werte: Überstunden
   - Negative Werte: Minusstunden

### Status-Bestimmung

Der Status einer **Anwesenheit** wird automatisch basierend auf den Arbeitsstunden bestimmt:

- **Abwesend** ("Absent"): Wenn keine Arbeitsstunden erfasst wurden (0 Stunden)
- **Halbtag** ("Half Day"): Wenn die Arbeitsstunden weniger als 57,5% der erwarteten Arbeitsstunden betragen
- **Anwesend** ("Present"): Wenn die Arbeitsstunden mehr als 57,5% der erwarteten Arbeitsstunden betragen

**Hinweis**: Bei Urlaub oder Krankheit wird der Status durch den Urlaubstyp bestimmt und nicht automatisch berechnet.

### Löschung von Zeiterfassungen bei Urlaub/Krankheit

Wenn eine **Anwesenheit** mit einem Urlaubstyp (Urlaub oder Krankheit) erstellt oder aktualisiert wird und das Datum heute oder in der Vergangenheit liegt, löscht das System automatisch ungenutzte **Zeiterfassung**-Entwürfe für diesen Tag.

Eine **Zeiterfassung** wird gelöscht, wenn:
- Sie noch im Entwurfsstatus ist (nicht eingereicht)
- Die Arbeitszeit "0:00" beträgt
- Sie für denselben Mitarbeiter und denselben Tag wie die **Anwesenheit** existiert

**Hinweis**: Wenn keine löschbare **Zeiterfassung** gefunden wird (z.B. weil sie bereits bearbeitet wurde), wird ein Fehler (DocType: **Fehlerprotokoll**) protokolliert, aber die **Anwesenheit** wird trotzdem erstellt.

### Automatische Erstellung von Abwesend-Anwesenheiten

Das System erstellt täglich automatisch **Anwesenheit**-Dokumente mit Status "Abwesend" für alle **Zeiterfassung**-Entwürfe, die:
- Noch nicht eingereicht wurden (Entwurfsstatus)
- Ein Datum in der Vergangenheit haben
- Für die noch keine **Anwesenheit** existiert

Dies stellt sicher, dass auch vergessene oder nicht eingereichte Zeiterfassungen in der Anwesenheitsstatistik berücksichtigt werden.

## Erwartete Arbeitszeiten

### Konfiguration

Jeder Mitarbeiter hat eine Child Table **Erwartete Arbeitsstunden des Mitarbeiters**, in der die erwarteten täglichen Arbeitsstunden mit Gültigkeitsdatum konfiguriert werden können.

### Felder

- *Gültig ab* (*valid_from*): Ab welchem Datum diese erwarteten Arbeitsstunden gelten
- *Erwartete tägliche Arbeitsstunden* (*expected_daily_working_hours*): Die Anzahl der Stunden, die an einem normalen Arbeitstag erwartet werden

### Validierung

Beim Speichern eines Mitarbeiters werden folgende Validierungen durchgeführt:

- **Frühestes Datum**: Das früheste Datum in den erwarteten Arbeitsstunden muss dem *Beitrittsdatum* des Mitarbeiters entsprechen
- **Mindestwert**: Die erwarteten täglichen Arbeitsstunden dürfen nicht kleiner als 0 Stunden sein
- **Höchstwert**: Die erwarteten täglichen Arbeitsstunden dürfen nicht größer als 12 Stunden sein

### Verwendung in Anwesenheits-Berechnungen

Bei der Berechnung der Metriken für eine **Anwesenheit** wird das System:

1. Das passende Eintrag in den erwarteten Arbeitsstunden finden, der für das Anwesenheitsdatum gültig ist
2. Die erwarteten täglichen Arbeitsstunden aus diesem Eintrag verwenden
3. Diese Werte für die Berechnung von Gleitzeit und Status verwenden

**Beispiel**: Wenn ein Mitarbeiter ab dem 1. Januar 8 Stunden und ab dem 1. Juli 7 Stunden erwartete Arbeitszeit hat, wird für eine Anwesenheit am 15. März die 8-Stunden-Regelung verwendet.

### Update-Mechanismus bei Änderungen

Wenn die erwarteten Arbeitsstunden eines Mitarbeiters geändert werden, können alle bestehenden **Anwesenheit**-Dokumente dieses Mitarbeiters aktualisiert werden:

1. Öffnen Sie den Mitarbeiter
2. Klicken Sie auf *Erwartete Stunden ändern/hinzufügen*
3. Nehmen Sie Ihre Änderungen vor
4. Klicken Sie auf *Speichern & Anwesenheiten aktualisieren*

Das System aktualisiert dann automatisch alle gebuchten **Anwesenheit**-Dokumente dieses Mitarbeiters mit den neuen erwarteten Arbeitsstunden und berechnet die Gleitzeit neu.

**Hinweis**: Nur System Manager können die erwarteten Arbeitsstunden bearbeiten.

## Flexitime-Berechnung

### Berechnung aus Anwesenheit

Die Gleitzeit wird für jede **Anwesenheit** automatisch berechnet als:

**Gleitzeit = Tatsächliche Arbeitsstunden - Erwartete Arbeitsstunden**

- **Positive Gleitzeit**: Der Mitarbeiter hat mehr gearbeitet als erwartet (Überstunden)
- **Negative Gleitzeit**: Der Mitarbeiter hat weniger gearbeitet als erwartet (Minusstunden)
- **Null**: Der Mitarbeiter hat genau die erwarteten Stunden gearbeitet

### Besondere Fälle

- **Urlaub**: Bei normalem Urlaub wird die Gleitzeit auf 0 gesetzt
- **Ausgleichszeit**: Bei Ausgleichszeit (compensatory leave) wird die erwartete Arbeitszeit als negative Gleitzeit verbucht
- **Abwesend**: Wenn keine Arbeitsstunden erfasst wurden, wird keine Gleitzeit berechnet

### Gleitzeitkorrektur

Manuelle Korrekturen des Gleitzeitkontos können über **Gleitzeitkorrektur**-Dokumente vorgenommen werden. Dies ist nützlich für:

- Startsaldo bei Systemwechsel
- Manuelle Anpassungen aus besonderen Gründen
- Korrekturen von Fehlern

Ein **Gleitzeitkorrektur**-Dokument enthält:
- *Mitarbeiter*: Der betroffene Mitarbeiter
- *Datum*: Das Datum der Korrektur
- *Gleitzeitstunden*: Die Anzahl der Stunden, die zum Saldo hinzugefügt oder abgezogen werden sollen

**Hinweis**: Positive Werte erhöhen das Saldo, negative Werte verringern es.

### Aktuelle vs. zukünftige Balance

Das System unterscheidet zwischen:

1. **Aktuelles Saldo** (*current_balance*):
   - Letzte manuelle **Gleitzeitkorrektur** (falls vorhanden)
   - Plus die Summe aller Gleitzeit aus **Anwesenheit**-Dokumenten bis heute

2. **Zukünftige Saldoänderungen** (*future_balance_changes*):
   - Summe aller Gleitzeit aus zukünftigen **Anwesenheit**-Dokumenten (z.B. genehmigte Überstundenreduzierungen)

3. **Zukünftiges Saldo** (*future_balance*):
   - Aktuelles Saldo plus zukünftige Saldoänderungen

### Berücksichtigung offener Zeiterfassungen

Offene (noch nicht eingereichte) **Zeiterfassung**-Dokumente werden in der Saldo-Berechnung berücksichtigt:

- **Überfällige Zeiterfassungen**: Entwürfe mit einem Datum in der Vergangenheit werden als "Abwesend" behandelt und reduzieren das Saldo entsprechend
- Diese werden in Berichten als "Überfällige Zeiterfassungen" angezeigt

**Hinweis**: Sobald eine **Zeiterfassung** eingereicht wird, wird die entsprechende **Anwesenheit** aktualisiert und die Gleitzeit korrekt berechnet.

## Update von Anwesenheiten bei Änderungen

Wenn sich die erwarteten Arbeitsstunden eines Mitarbeiters ändern, werden alle bestehenden **Anwesenheit**-Dokumente dieses Mitarbeiters automatisch aktualisiert:

1. Die erwarteten Arbeitsstunden werden neu berechnet basierend auf dem Anwesenheitsdatum
2. Die Gleitzeit wird neu berechnet
3. Der Status wird bei Bedarf neu bestimmt

Dies stellt sicher, dass historische Daten konsistent bleiben, auch wenn sich die erwarteten Arbeitszeiten im Laufe der Zeit ändern.

