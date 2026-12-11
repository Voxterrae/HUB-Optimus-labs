# GovTech DE

![Stilisierte Verwaltungsstellen, verbunden durch eine nachvollziehbare Übermittlung mit Empfangspunkt](assets/govtech-de.svg)

**Digitale Anträge zwischen Onlinediensten und Behörden nachvollziehbar übergeben.**

GovTech DE ist ein unabhängiges Vorhaben von Voxterrae / HUB_Optimus. Es ist kein Behördenportal und kein Ersatz für die Online-Ausweisfunktion, die BundID oder ein Fachverfahren. Ziel ist eine ergänzende Komponente: Sie macht sichtbar, ob ein Vorgang lediglich übermittelt, technisch angenommen oder tatsächlich fachlich entschieden wurde.

## Vorführung: Wohnsitz ummelden

[![Technische Empfangsbestätigung zu einem synthetischen Vorgang in der Labordemo](assets/govtech-de-adresswechsel.png)](assets/govtech-de-adresswechsel.mp4?raw=true)

[MP4 direkt fürs Smartphone öffnen oder herunterladen (58 s)](assets/govtech-de-adresswechsel.mp4?raw=true) · [Textfassung der Vorführung (DE)](docs/govtech-de-adresswechsel-textfassung.md)

Die schematische Demo zeigt, wie ein synthetischer Antrag vom Bürgerportal zum simulierten Fachverfahren gelangt und wie die technische Empfangsbestätigung ins Portal zurückkehrt. Das spätere Ergebnis wird getrennt dargestellt. Keine Echtdaten, keine Behördenanbindung und kein FIT-Connect-Echtbetrieb.

**Urheberschaft:** Voxterrae / HUB_Optimus Labs. Gründer: Benjamin Gerrit Hoff. Aufbereitung mit Unterstützung von Optimus IA. SHA-256 des Videos: `670997eaa6785e7f82d56b31c4003bb0b8a7183c1d8141bb63bf04a64f2092cf`.

## So soll es funktionieren

1. **Einreichen.** Ein vorhandener Onlinedienst prüft, welche Angaben benötigt werden, und erzeugt eine eindeutige Referenz. Es werden nur die für das Verfahren erforderlichen Daten übergeben.
2. **Übermitteln.** Der technische Adapter übergibt die Einreichung an den dafür vorgesehenen Zustellpunkt. Eine Wiederholung nach einer unterbrochenen Verbindung darf keinen zweiten Vorgang erzeugen.
3. **Empfang bestätigen.** Das empfangende System prüft die Einreichung. Technische Annahme oder Zurückweisung werden getrennt von der fachlichen Entscheidung angezeigt.
4. **Entscheidung nachvollziehen.** Das verantwortliche Fachverfahren meldet die Entscheidung über einen dafür zugelassenen Rückkanal. Bis dahin bleibt sie offen. Ein Empfangsnachweis ist kein Bescheid.

## Was heute nachgewiesen ist

- **M1:** 12 von 12 Labortests erfolgreich. Darunter vier Tests zum Wiederanlauf nach einem Prozessabbruch mit getrennten lokalen Datenspeichern.
- **M2:** 14 von 14 Labortests erfolgreich. Geprüft wurden unter anderem Wiederholungen, widersprüchliche Ereignisse, unterschiedliche Lieferreihenfolgen und die Trennung von Transportstatus und Entscheidung. [Prüfnachweis](https://github.com/Voxterrae/HUB-Optimus-labs/issues/1#issuecomment-7565455729)
- **M3:** Die lokale Demo mit zwei simulierten Stellen wurde in 20 von 20 Tests geprüft. Zehn von zehn Durchläufen starteten aus einem frisch entpackten Archiv. Der Median bis zur Anzeige des Empfangs lag bei rund 171 ms auf einem Debian-Testrechner. Gemessen wurden Archivprüfung, Entpacken, Übergabe, Wiederholung und Empfangsanzeige; kein Download, keine menschliche Eingabe und keine Behördenanbindung. [Prüfnachweis](https://github.com/Voxterrae/HUB-Optimus-labs/issues/1#issuecomment-7565647972)
- **.NET-Labor:** 10/10 synthetische Vorgänge nach Neustart wiedergefunden; keine Dubletten. [Nachweis](https://github.com/Voxterrae/HUB_Optimus/issues/2248#issuecomment-7633554721). Separat: 16/16 lokale Prüfungen für geschützte Anhänge und technische Empfangsbestätigungen. [Nachweis](https://github.com/Voxterrae/HUB-Optimus-labs/issues/1#issuecomment-7634304910).
- Alle Nachweise verwenden ausschließlich synthetische Daten. Es gibt keine Anbindung an einen echten Zustellpunkt und keine Freigabe für den Produktivbetrieb.

## Vom Labor zum Pilotbetrieb

| Etappe | Prüfkriterium |
|---|---|
| **Installierbare Demo** | Zwei simulierte Stellen; aus einem frischen Verzeichnis starten, einmal einreichen, dieselbe Nachricht wiederholen und genau einen Vorgang mit nachvollziehbarem Empfang sehen. |
| **Technische Anbindung** | Die bisherigen v2-Laborbelege bleiben gültig für ihren Umfang. Für FIT-Connect v3 wurde die offizielle .NET-Bibliothek lokal geladen; die institutionelle Ende-zu-Ende-Prüfung steht aus. |
| **Behördlicher Pilot** | Erst nach Vertragsabschluss, bestätigter Finanzierung und schriftlich geklärten Zuständigkeiten, Datenschutz-, Sicherheits- und Betriebsanforderungen. |
| **Regelbetrieb** | Erst nach dokumentierter Abnahme, mit Betriebshandbuch, Support, Überwachung und Rückfallverfahren. |

**Verbindliche Grenze:** Keine behördliche Pilotierung oder Inbetriebnahme ohne unterzeichneten offiziellen Vertrag und freigegebene Finanzierung. Die Labordemo verarbeitet keine personenbezogenen Echtdaten und ist keine Zusage eines behördlichen Einsatzes.

Bei der Demo messen wir die Zeit vom Start in einer frischen Umgebung bis zum nachgewiesenen Empfang. Für einen behördlichen Einsatz versprechen wir keinen Termin, bevor Testzugang, Vertrag und Abnahmebedingungen vorliegen.

## Vertrag und Vergütung

Die öffentliche Projektbeschreibung und die Vorführung sind kein kostenloses Nutzungsangebot. Umfang, Preis und Nutzungsrechte für Bereitstellung, Integration, Betrieb, Wartung und Support werden vertraglich vereinbart. Es werden hier keine Preise oder Vergaben zugesagt. Die diplomatische Arbeit im Open Framework ist davon getrennt und nicht Teil dieses kommerziellen Angebots.

## Dokumentation und Mitwirkung

- [Projektübersicht von HUB_Optimus](https://github.com/Voxterrae/HUB_Optimus/blob/main/docs/project/PUBLIC_PROJECT_MAP.md): Kernsystem, weitere Werkzeuge und Einstieg für Mitwirkende. Dieses Labor bleibt vom Kernsystem getrennt.

- [Entwicklungsstand und Prüfnachweise](https://github.com/Voxterrae/HUB-Optimus-labs/issues/1)
- [Offizielle FIT-Connect-Dokumentation zur Einreichungsprüfung](https://docs.fitko.de/fit-connect/docs/receiving/verification/)
- Hinweise zu Verständlichkeit, Barrierefreiheit und Fehlerfällen sind willkommen. Bitte keine personenbezogenen Daten, Zugangsdaten oder echten Akten in GitHub einstellen.
