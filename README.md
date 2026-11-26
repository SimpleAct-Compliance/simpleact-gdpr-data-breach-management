# Datenschutzverletzungen: erkennen, melden, dokumentieren

**Die 72 Stunden laufen ab Kenntnis – nicht ab Aufklärung.** Ein Verfahren für Meldungen nach Art. 33 DSGVO, Benachrichtigungen nach Art. 34 und die Dokumentationspflicht, die auch für nicht gemeldete Vorfälle gilt.

*A procedure for personal data breach notification under Articles 33 and 34 GDPR, including the documentation duty that applies to breaches you decide not to report.*

---

## Das Problem

Die meisten Organisationen scheitern nicht an der Meldung selbst. Sie scheitern an den zwei Stunden davor: Niemand weiß, ob das, was gerade passiert ist, überhaupt eine Verletzung im Sinne der DSGVO ist, und niemand weiß, wann die Uhr zu laufen begonnen hat.

Beides entscheidet sich, bevor ein Formular ausgefüllt wird. Dieses Repository beschreibt die Entscheidungen in der Reihenfolge, in der sie anfallen.

## Drei Arten von Verletzung

Art. 4 Nr. 12 DSGVO ist weiter gefasst, als der Alltagsbegriff „Datenleck" vermuten lässt. Erfasst ist jede Verletzung der Sicherheit, die zu Vernichtung, Verlust, Veränderung oder unbefugter Offenlegung von oder unbefugtem Zugang zu personenbezogenen Daten führt.

| Art | Was passiert ist | Typisches Beispiel |
|---|---|---|
| **Vertraulichkeit** | Unbefugte haben Daten gesehen oder erhalten | E-Mail an den falschen Verteiler, offener Speicher |
| **Integrität** | Daten wurden unbefugt verändert | manipulierte Datensätze, fehlerhafter Import über Bestand |
| **Verfügbarkeit** | Daten sind weg oder unerreichbar | Verschlüsselung durch Schadsoftware, gelöschtes Backup |

Die dritte wird am häufigsten übersehen. Ein Ausfall, nach dem Daten unwiederbringlich fehlen, ist meldepflichtig – auch ohne dass jemand von außen hereingekommen ist.

## Wann die Uhr startet

„Kenntnis" bedeutet nicht Gewissheit über Ursache, Umfang und Verantwortliche. Sie liegt vor, sobald hinreichende Sicherheit darüber besteht, **dass** ein Sicherheitsvorfall zu einer Verletzung personenbezogener Daten geführt hat. Eine kurze Prüfphase zur Feststellung dieses Umstands ist zulässig; sie darf nicht dazu dienen, den Fristbeginn hinauszuschieben.

Praktische Folge: Die Frist beginnt in der Regel deutlich früher, als das Bauchgefühl sagt – und sie endet oft, bevor die forensische Aufklärung abgeschlossen ist. Art. 33 Abs. 4 lässt deshalb ausdrücklich zu, schrittweise zu melden.

## Die drei Entscheidungen

1. **Ist es eine Verletzung?** – Art. 4 Nr. 12, unabhängig von Verschulden und Schadenshöhe
2. **Muss sie gemeldet werden?** – Art. 33: ja, außer sie führt voraussichtlich **nicht** zu einem Risiko
3. **Müssen Betroffene benachrichtigt werden?** – Art. 34: nur bei voraussichtlich **hohem** Risiko

Zwei Schwellen, nicht eine. Zwischen „kein Risiko" und „hohes Risiko" liegt der Bereich, der gemeldet, aber nicht an Betroffene kommuniziert wird – statistisch der häufigste Fall.

Fällt die Entscheidung gegen eine Meldung, entsteht daraus keine Erleichterung, sondern eine Begründungspflicht: Art. 33 Abs. 5 verlangt die Dokumentation **jeder** Verletzung, einschließlich der Gründe für das Unterlassen.

## Inhalt

| Dokument | Inhalt |
|---|---|
| [Erkennen und bewerten](./knowledge-base/erkennen-und-bewerten.md) | Was zählt als Verletzung, wann Kenntnis vorliegt, wie das Risiko bestimmt wird |
| [Meldung an die Aufsichtsbehörde](./knowledge-base/meldung-art-33.md) | Pflichtinhalte, Nachmeldung, Zuständigkeit, Rolle des Auftragsverarbeiters |
| [Benachrichtigung der Betroffenen](./knowledge-base/benachrichtigung-art-34.md) | Wann sie nötig ist, die drei Ausnahmen, wie der Text aussehen muss |
| [Vorlage: Meldung](./templates/meldeformular.md) | Zum Ausfüllen, gegliedert nach Art. 33 Abs. 3 |
| [Vorlage: Verletzungsregister](./templates/verletzungsregister.md) | Für die Dokumentationspflicht nach Art. 33 Abs. 5 |

## Abgrenzung zum AI Act

Ein Vorfall kann beide Regelwerke auslösen – und dann laufen **zwei** Uhren mit unterschiedlichen Fristen, Adressaten und Inhalten nebeneinander. Die Meldewege nach dem AI Act, die Marktbeobachtung und die Verzahnung mit diesem Verfahren stehen im Schwester-Repository: [Incident Management](https://github.com/SimpleAct-Compliance/simpleact-incident-management).

Wer beides in einem Verfahren führt, spart die doppelte Erfassung – aber nicht die doppelte Frist.

## In Software umsetzen

[SimpleAct](https://simpleact.de) führt Vorfälle mit Fristenuhr, Risikobewertung und einem Register, das jede Änderung mit Zeitstempel protokolliert: **[simpleact.de](https://simpleact.de)**

## Stand und Lizenz

Zuletzt aktualisiert: 2026-11-26 · MIT – frei nutzbar, auch kommerziell. Keine Rechtsberatung.
