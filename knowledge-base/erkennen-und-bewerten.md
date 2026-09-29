# Erkennen und bewerten

## Was überhaupt eine Verletzung ist

Art. 4 Nr. 12 DSGVO definiert die Verletzung des Schutzes personenbezogener Daten als eine Verletzung der Sicherheit, die zur Vernichtung, zum Verlust, zur Veränderung oder zur unbefugten Offenlegung von beziehungsweise zum unbefugten Zugang zu personenbezogenen Daten führt — ob unbeabsichtigt oder unrechtmäßig.

Drei Dinge folgen daraus, die in der Praxis regelmäßig falsch eingeschätzt werden:

**Es braucht keinen Angreifer.** Die häufigste gemeldete Verletzung in Deutschland ist der Fehlversand. Eine E-Mail mit offenem Verteiler, ein Brief im falschen Umschlag, ein Exportfile an den falschen Empfänger — alles Verletzungen.

**Es braucht keinen Schaden.** Ob ein Schaden eingetreten ist, gehört zur Risikobewertung, nicht zur Frage, ob überhaupt eine Verletzung vorliegt.

**Es braucht keinen Dritten.** Ein intern unbefugter Zugriff ist ebenso erfasst wie ein externer. Wer in einem System Daten einsehen kann, die für seine Aufgabe nicht erforderlich sind, und das auch tut, löst denselben Tatbestand aus.

## Die drei Schutzziele

| Verletzt | Frage | Woran man es merkt |
|---|---|---|
| Vertraulichkeit | Hat jemand Daten gesehen, der nicht durfte? | Fehlversand, offene Freigabe, gestohlenes Gerät, Zugriff über fremdes Konto |
| Integrität | Sind Daten unbefugt verändert worden? | falsche Zuordnung nach Import, manipulierte Datensätze |
| Verfügbarkeit | Sind Daten weg oder unerreichbar? | Schadsoftware, versehentliche Löschung, defektes und nicht geprüftes Backup |

Ein einzelner Vorfall kann mehrere Ziele gleichzeitig verletzen. Verschlüsselnde Schadsoftware, die vor der Verschlüsselung Daten abgezogen hat, trifft Verfügbarkeit und Vertraulichkeit — und die beiden Teile werden unterschiedlich bewertet.

## Wann Kenntnis vorliegt

Der Fristbeginn ist der am häufigsten bestrittene Punkt einer Meldung. Kenntnis liegt vor, sobald hinreichende Sicherheit darüber besteht, dass ein Sicherheitsvorfall zu einer Verletzung personenbezogener Daten geführt hat.

Das ist ein niedrigerer Maßstab als Aufklärung. Nicht erforderlich sind:

- Kenntnis der Ursache
- Kenntnis des vollständigen Umfangs
- Kenntnis der betroffenen Personen im Einzelnen
- Abschluss einer forensischen Untersuchung

Eine **kurze** Prüfphase ist zulässig, um festzustellen, ob überhaupt etwas passiert ist — etwa wenn eine Warnmeldung auch ein Fehlalarm sein kann. Sie beginnt mit dem ersten Hinweis und darf nicht dazu dienen, den Fristbeginn zu verschieben. Wer nach drei Tagen interner Abstimmung „Kenntnis erlangt", hat die Frist bereits verletzt und dokumentiert das mit jedem Kalendereintrag selbst.

**Praktisch:** Der Zeitpunkt der Kenntnis gehört mit Datum und Uhrzeit ins Register, zusammen mit der Begründung, warum genau dieser Zeitpunkt gewählt wurde. Ohne diese Begründung steht in einer Prüfung Aussage gegen Aussage.

### Wer für die Organisation Kenntnis erlangt

Kenntnis eines Mitarbeiters, der den Vorfall bemerkt, ist Kenntnis der Organisation — nicht erst die Kenntnis der Geschäftsführung oder des Datenschutzbeauftragten. Ein Meldeweg, der Vorfälle zuerst durch drei Hierarchieebenen schickt, verkürzt die verbleibende Frist, er verlängert sie nicht.

Daraus folgt die wichtigste organisatorische Maßnahme dieses ganzen Verfahrens: **Jede Person, die einen Vorfall bemerken könnte, muss wissen, wohin sie ihn in der nächsten Stunde meldet.** Alles andere ist nachgelagert.

## Risiko bestimmen

Die DSGVO kennt an dieser Stelle zwei Schwellen:

| Schwelle | Folge | Rechtsgrundlage |
|---|---|---|
| voraussichtlich **kein** Risiko | keine Meldung, aber Dokumentation | Art. 33 Abs. 1 Halbsatz 2 |
| Risiko | Meldung an die Aufsichtsbehörde | Art. 33 Abs. 1 |
| voraussichtlich **hohes** Risiko | zusätzlich Benachrichtigung der Betroffenen | Art. 34 Abs. 1 |

Die Bewertung richtet sich auf das Risiko **für die Rechte und Freiheiten natürlicher Personen** — nicht auf das Risiko für die Organisation. Reputationsschaden des Unternehmens ist kein Kriterium.

### Kriterien, die die Einschätzung tragen

- **Art der Verletzung** — Offenlegung wiegt anders als vorübergehende Nichtverfügbarkeit
- **Art und Sensibilität der Daten** — besondere Kategorien nach Art. 9, Daten zu Straftaten nach Art. 10, Finanz- und Ausweisdaten
- **Identifizierbarkeit** — sind die Daten ohne Zusatzwissen einer Person zuzuordnen
- **Schwere der möglichen Folgen** — Identitätsdiebstahl, finanzieller Verlust, Diskriminierung, Rufschädigung, Aufhebung einer Pseudonymisierung
- **Besonderheiten der Betroffenen** — Kinder, Beschäftigte im Abhängigkeitsverhältnis, Patienten, schutzbedürftige Gruppen
- **Anzahl** — nachrangig, aber nicht unerheblich
- **Dauerhaftigkeit** — lässt sich die Wirkung zurückholen oder nicht

### Der häufigste Bewertungsfehler

Verschlüsselung wird als pauschaler Freibrief behandelt. Sie senkt das Risiko erheblich — aber nur, wenn der Schlüssel nicht mitbetroffen ist, das Verfahren dem Stand der Technik entspricht und eine Kopie der Daten weiterhin verfügbar ist. Fehlt Letzteres, bleibt eine Verfügbarkeitsverletzung bestehen, auch wenn die Vertraulichkeit gewahrt ist.

## Die Dokumentationspflicht gilt immer

Art. 33 Abs. 5 verlangt die Dokumentation **aller** Verletzungen — einschließlich der Fälle, die nicht gemeldet wurden. Festzuhalten sind die mit der Verletzung zusammenhängenden Fakten, ihre Auswirkungen und die ergriffenen Abhilfemaßnahmen.

Der Zweck ist ausdrücklich, der Aufsichtsbehörde die Überprüfung zu ermöglichen. Eine Entscheidung gegen die Meldung ist damit kein Verzicht auf Arbeit, sondern eine Entscheidung, die tragfähig begründet sein muss. Wer nicht meldet und nicht dokumentiert, verletzt zwei Pflichten statt keiner.

## Verwandtes

- [Meldung an die Aufsichtsbehörde](./meldung-art-33.md)
- [Benachrichtigung der Betroffenen](./benachrichtigung-art-34.md)
- [Vorlage: Verletzungsregister](../templates/verletzungsregister.md)

---

Keine Rechtsberatung. Stand: September 2026.
