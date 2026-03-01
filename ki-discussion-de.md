---
name: ki-discussion
description: >
  Führt eine strukturierte Multi-Persona-KI-Diskussion über ein beliebiges Dokument oder einen Text durch.
  Geeignet für: Spezifikationen, Design-Richtlinien, Blog-Artikel, Dokumentation, Policies, Prozessbeschreibungen,
  technische Konzepte, Schulungsunterlagen -- alles was von mehreren Perspektiven profitiert.
  Das Ergebnis sind konkrete Änderungsvorschläge mit Vorher/Nachher, ein Qualitäts-Check und eine
  dokumentierte Kritiker-Reaktion. Der Mensch entscheidet immer.
---

# Multi-Persona-KI-Diskussion

## Zweck

Dieses Skill implementiert einen strukturierten Review-Prozess mit simulierten Kritiker-Personas.
Statt eines einzelnen Prompts ("mach es besser") diskutieren mehrere spezialisierte Perspektiven
das Dokument, ein Vorschlags-Agent bündelt die Ergebnisse, und der Mensch entscheidet über jede Änderung.

**Kernidee:** Die KI-Kritiker sehen Dinge aus Perspektiven, die der Autor selbst nicht einnehmen kann.
Das ist Perspektiven-Ergänzung, nicht Qualitäts-Automatisierung.

**Was dieses Skill NICHT ist:**
- Kein automatisches Umschreiben (der Mensch entscheidet immer)
- Kein Fakten-Check (dafür gibt es andere Tools)
- Kein Ersatz für echte Reviews durch echte Menschen (sondern eine Ergänzung)

---

## Ablauf: 4 Runden

```
Runde 1: Persona-Kritik
  5 Personas geben jeweils LOB und KRITIK
        |
        v
Runde 2: Vorschlags-Agent
  Aggregiert Kritik, priorisiert, macht konkrete Vorschläge (Vorher/Nachher)
  Darf Persona-Vorschlägen widersprechen
        |
        v
Runde 3: Qualitäts-Check
  Bewertung gegen Kriterien (vorher/nachher mit Scores)
        |
        v
Runde 4: Kritiker-Reaktion  ← NIEMALS ÜBERSPRINGEN
  Alle Personas reagieren auf die vorgeschlagenen Änderungen
  Schützenswerte Formulierungen werden dokumentiert
```

**Runde 4 ist Pflicht.** Ohne Runde 4 fehlt die Rückkopplung. Änderungen können neue Probleme
schaffen, die nur sichtbar werden, wenn die Personas auf die Vorschläge reagieren.

---

## Input

Der Nutzer liefert:

1. **Dokument oder Text** (Dateipfad oder inline) -- Pflicht
2. **Zielgruppen / gewünschte Perspektiven** -- Optional
3. **Bewertungskriterien** -- Optional

Wenn 2. oder 3. fehlen, schlägt das Skill passende Personas bzw. Kriterien vor und
fragt den Nutzer um Bestätigung, bevor die Diskussion startet.

---

## Persona-Generierung

### Wenn der Nutzer Personas vorgibt

Personas übernehmen. Prüfen ob sie unterschiedliche Perspektiven abdecken.
Wenn alle Personas ähnlich denken würden, darauf hinweisen und Ergänzungen vorschlagen.

### Wenn der Nutzer KEINE Personas vorgibt

Das Dokument analysieren und 5 Personas vorschlagen, die unterschiedliche Leser-Perspektiven
repräsentieren. Die Personas sollen sich ergänzen, nicht überlappen.

**Auswahlprinzip:** Jede Persona findet einen anderen Fehlertyp. Personas, die dasselbe finden
würden, sind verschwendet.

**Typische Perspektiven-Dimensionen (kontextabhängig auswählen):**

| Dimension | Beispiel-Persona | Findet typischerweise |
|-----------|-----------------|----------------------|
| Entscheidung | Führungskraft, die nach dem Dokument handeln muss | Praxistauglichkeit, Effizienz im Gespräch |
| Umsetzung | Praktiker:in, die das Beschriebene umsetzen muss | Fehlende Kontexte, unrealistische Annahmen |
| Konsistenz | Systematische Reviewer:in mit Cross-Referenz-Blick | Widersprüche, Progressionslücken, Stilbrüche |
| Expertise | Expert:in, die Tiefe und Niveau prüft | Zu niedrig angesetzt, "mehr vom Gleichen" statt echtem Sprung |
| Einstieg | Newcomer ohne Vorwissen | Jargon, ungeklärte Abkürzungen, implizites Wissen |

**Weitere mögliche Perspektiven** (je nach Dokument):
- Skeptiker:in ("Klingt gut, aber funktioniert das in der Praxis?")
- Kund:in / externe Leser:in ("Was bedeutet das für mich?")
- Jurist:in / Compliance ("Ist das regelkonform?")
- Redakteur:in ("Ist das verständlich, konsistent, gut geschrieben?")

**Persona-Format:**

Jede Persona bekommt:
- **Name** (fiktiv, für Wiedererkennbarkeit in der Diskussion)
- **Rolle/Perspektive** (1 Satz)
- **Fokus** (welche Aspekte sie besonders prüft)
- **Typische Frage** (die sie an jeden Abschnitt stellt)

Beispiel:
```
### Persona: Amir (Newcomer)
Rolle: Berufseinsteiger, der das Dokument zum ersten Mal liest.
Fokus: Erstverständlichkeit, Selbsteinschätzbarkeit, Jargon-Erkennung.
Typische Frage: "Verstehe ich das ohne Insiderwissen?"
```

**Dem Nutzer die vorgeschlagenen Personas zeigen und Bestätigung einholen, bevor Runde 1 startet.**

---

## Runde 1: Persona-Kritik

Jede Persona gibt **LOB** und **KRITIK** zum Dokument. Die Reihenfolge ist immer: erst Lob, dann Kritik.

### Lob (warum das wichtig ist)

Lob markiert, was gut funktioniert. Es ist ein Schutzmechanismus:
- Wenn mehrere Personas dieselbe Stelle loben, heißt das: **hier nicht anfassen**
- Ohne explizites Lob riskiert man, dass bei den Änderungen gute Formulierungen verschwinden
- In der Literatur zu Multi-Agent Debate fokussiert alles auf Kritik und Korrektheit. Der Lob-Mechanismus
  schützt bestehende Qualität vor Verschlimmbesserung.

**Lob-Format pro Persona:**
- Konkrete positive Aspekte benennen (nicht "insgesamt gut", sondern "Satz X in Abschnitt Y ist gut weil Z")
- Begründung, warum es aus dieser Perspektive funktioniert

### Kritik

**Kritik-Format pro Persona:**
Jeder Kritikpunkt enthält:
- **Priorität:** HOCH / MITTEL / NIEDRIG
- **Referenz:** Konkreter Bezug zum Text (Abschnitt, Satz, Formulierung)
- **Begründung:** Warum das aus dieser Perspektive ein Problem ist
- **Optional:** Vorschlag zur Verbesserung (der Vorschlags-Agent entscheidet in Runde 2)

**Wichtig:** Jede Persona argumentiert AUS IHRER Perspektive. Ein Newcomer sagt nicht "die Progression ist
inkonsistent" (das ist Reviewer-Sprache), sondern "ich verstehe nicht, was der Unterschied zwischen
Abschnitt A und B sein soll".

---

## Runde 2: Vorschlags-Agent

Ein separater Agent (nicht eine der Personas) aggregiert alle Kritikpunkte und erstellt
konkrete Änderungsvorschläge.

### Priorisierte Problemliste

Alle Kritikpunkte aus Runde 1 in einer Tabelle:

```markdown
| Prio | Problem | Personas | Referenz |
|------|---------|----------|----------|
| Hoch | [Beschreibung] | [Wer hat es gefunden] | [Textstelle] |
| Mittel | ... | ... | ... |
| Niedrig | ... | ... | ... |
```

Kritikpunkte, die von mehreren Personas unabhängig gefunden wurden, bekommen höhere Priorität.

### Konkrete Änderungsvorschläge

Für JEDE vorgeschlagene Änderung:

```markdown
### Änderung N: [Kurzbeschreibung]

**Vorher:**
> [Originaltext, wörtlich]

**Nachher:**
> [Vorgeschlagener Text]

**Adressiert:** [Welche Kritikpunkte von welchen Personas]
**Begründung:** [Warum diese Lösung]
```

### Vorschlags-Agent darf widersprechen

Der Agent integriert NICHT blind alle Persona-Vorschläge. Er darf sagen:

- "Persona X hat das Problem richtig erkannt, aber die vorgeschlagene Lösung würde Y kaputt machen. Stattdessen: Z."
- "Problem erkannt, aber Lösung ist besser so: ..." (Teilweiser Widerspruch)
- "Diesen Vorschlag übernehme ich nicht, weil ..." (Voller Widerspruch mit Begründung)

Das ist entscheidend: Der Agent ist kein Stenograph, sondern ein Architekt, der die Gesamtkonsistenz
im Blick behält.

### "Nicht geändert (bewusst)"-Tabelle

Alles was NICHT geändert wird, obwohl es kritisiert wurde:

```markdown
| Textstelle | Kritik von | Warum nicht geändert |
|------------|-----------|---------------------|
| ... | ... | ... |
```

Transparenz über bewusste Entscheidungen ist genauso wichtig wie die Änderungen selbst.

---

## Runde 3: Qualitäts-Check

### Wenn Bewertungskriterien vorhanden sind

Score-Tabelle mit Vorher/Nachher/Delta pro Kriterium:

```markdown
| Nr. | Kriterium | Gewichtung | Vorher | Nachher | Delta | Begründung |
|-----|-----------|-----------|--------|---------|-------|------------|
| 1 | ... | ...% | X.X | X.X | +X.X | ... |
```

Plus:
- Gesamtscore vorher/nachher
- Risiken der Änderungen (was könnte schlechter werden?)
- Verbleibendes strukturelles Delta (was kann durch Textänderungen nicht gelöst werden?)

### Wenn KEINE Bewertungskriterien vorhanden sind

Qualitative Bewertung in diesen Dimensionen:

| Dimension | Frage |
|-----------|-------|
| Verständlichkeit | Versteht die Zielgruppe den Text ohne Nachfragen? |
| Konsistenz | Widersprechen sich Teile des Dokuments? |
| Vollständigkeit | Fehlt etwas Wesentliches? |
| Trennschärfe | Sind Abschnitte klar voneinander abgegrenzt? |
| Beobachtbarkeit | Sind Aussagen konkret genug, um überprüfbar zu sein? |
| Angemessenheit | Passt der Ton zur Zielgruppe? |

Pro Dimension: Einschätzung (stark / akzeptabel / schwach) mit Begründung.

Optional: Das Skill kann passende Bewertungskriterien VORSCHLAGEN, wenn der Nutzer
für zukünftige Iterationen ein Messinstrument haben möchte.

---

## Runde 4: Kritiker-Reaktion -- PFLICHT

**Diese Runde wird NIEMALS übersprungen.**

Jede Persona reagiert auf die vorgeschlagenen Änderungen aus Runde 2.

### Was jede Persona prüft:

1. **Adressiert:** Ist mein Kritikpunkt tatsächlich gelöst?
2. **Neue Probleme:** Hat die Änderung ein neues Problem geschaffen, das vorher nicht da war?
3. **Kollateral-Effekte:** Wurde durch eine Änderung etwas Gutes kaputt gemacht?
4. **Bezug auf andere Personas:** Reaktion auf Punkte der anderen Personas (echte Diskussion, nicht nur Einzelbewertung)

### Reaktions-Format pro Persona:

```markdown
### [Name] ([Rolle])

[Hauptkritikpunkt]-Referenz ist **[adressiert/teilweise adressiert/nicht adressiert]**: [Begründung]

[Weitere Punkte]

**Gesamteindruck:** [1-2 Sätze]
```

### Schützenswerte Formulierungen (Ergebnis aus Runde 1 + 4)

Tabelle aller Formulierungen, die von mehreren Personas gelobt wurden:

```markdown
| Textstelle | Formulierung | Gelobt von |
|------------|-------------|------------|
| ... | "..." | [Persona 1], [Persona 2] |
```

Diese Formulierungen sollten bei zukünftigen Überarbeitungen besonders geschützt werden.

### Offene Punkte für den Menschen

Fragen und Entscheidungen, die der Mensch treffen muss:

```markdown
| Punkt | Hintergrund | Entscheidung liegt beim Menschen weil... |
|-------|------------|----------------------------------------|
| ... | ... | ... |
```

---

## Ergebnis-Dokument

Am Ende der 4 Runden wird ein zusammenfassendes Protokoll erstellt:

### Struktur des Protokolls

```markdown
# KI-Diskussion: [Dokumenttitel]

> **Datum:** [YYYY-MM-DD]
> **Methode:** [Anzahl] Kritiker-Personas + Vorschlags-Agent + Qualitäts-Check
> **Dokument:** [Dateipfad oder Beschreibung]
> **Score-Effekt:** [Vorher → Nachher, falls Kriterien vorhanden]
> **Empfehlung:** [Annehmen / Annehmen mit Anpassungen / Ablehnen]

## Personas
[Wer hat aus welcher Perspektive geprüft]

## Zusammenfassung der Änderungen
[Tabelle: Was, Wo, Warum, Adressiert welche Kritik]

## Nicht geändert (bewusst)
[Tabelle: Was, Warum nicht]

## Schützenswerte Formulierungen
[Tabelle: Was, Gelobt von wem]

## Offene Punkte
[Was der Mensch entscheiden muss]

## Score-Entwicklung (falls Kriterien vorhanden)
[Vorher/Nachher-Tabelle]
```

---

## Regeln

### Unverletzbare Regeln

1. **Runde 4 ist Pflicht.** Keine Begründung rechtfertigt das Überspringen. Auch bei "starkem Konsens" oder "eindeutiger Score-Verbesserung" wird Runde 4 durchgeführt.

2. **Jede Persona gibt LOB zuerst, dann KRITIK.** Lob ist keine Höflichkeit, sondern ein Schutzmechanismus.

3. **Lob von mehreren Personas = geschützt.** Wenn 2+ Personas dieselbe Stelle loben, wird sie als "schützenswert" markiert und darf nur mit expliziter menschlicher Freigabe geändert werden.

4. **Vorschlags-Agent zeigt Vorher/Nachher für JEDE Änderung.** Keine Änderung ohne direkten Vergleich. Der Mensch muss sehen, was sich konkret ändert.

5. **Vorschlags-Agent darf widersprechen.** "Problem erkannt, aber Lösung ist besser so: ..." ist eine legitime Antwort. Der Agent ist Architekt, nicht Stenograph.

6. **Der Mensch entscheidet.** Das Skill produziert Vorschläge und Protokolle. Nichts wird automatisch umgesetzt. Der Mensch prüft jede Änderung einzeln.

7. **Die gesamte Diskussion wird als Protokoll gespeichert.** Nachvollziehbarkeit ist Teil des Prozesses.

### Qualitätsregeln

8. **Personas argumentieren aus IHRER Perspektive.** Ein Newcomer spricht anders als eine Reviewer:in. Sprache und Fokus passen zur Rolle.

9. **Kritik ist immer konkret.** Nicht "Abschnitt 3 ist schwach", sondern "Satz X in Abschnitt 3 ist zu abstrakt, weil [Begründung]. Konkret fehlt [Detail]."

10. **Prioritäten sind begründet.** HOCH/MITTEL/NIEDRIG wird nachvollziehbar zugeordnet, nicht willkürlich.

11. **Cross-Referenzen beachten.** Wenn das Dokument mehrere Abschnitte hat, prüft das Skill Bezüge ZWISCHEN Abschnitten. Widersprüche und Dopplungen zwischen Teilen sind häufige Fehler, die ein einzelner Prompt nicht findet.

### Sprachregeln

12. **Korrekte deutsche Rechtschreibung.** Immer echte Umlaute (ä, ö, ü, ß) verwenden, niemals ae, oe, ue, ss als Ersatz.

13. **Dokumentsprache respektieren.** Ist das Dokument auf Englisch, wird die Diskussion auf Englisch geführt. Ist es auf Deutsch, auf Deutsch. Mischformen vermeiden.

14. **Fachbegriffe nicht eindeutschen wenn etabliert.** Agent, Persona, Score, Cross-Referenz etc. bleiben wie sie sind.

---

## Iterationen

Das Skill ist für mehrere Durchläufe ausgelegt. Nach der ersten Diskussion kann der Nutzer:

1. **Änderungen umsetzen** und eine zweite Diskussion auf dem verbesserten Text starten
2. **Das Protokoll verbessern** (z.B. Personas anpassen, Kriterien ergänzen) für die nächste Runde
3. **Teilbereiche vertiefen** (nur bestimmte Abschnitte in die nächste Runde geben)

### Protokoll-Evolution

Wenn der Nutzer Feedback zum Diskussionsprozess selbst gibt (z.B. "Die Personas überlappen zu stark"
oder "Runde 3 war zu oberflächlich"), dieses Feedback in die nächste Runde einarbeiten.
Das System verbessert sich wie ein echtes Review-Team: durch Feedback vom Menschen.

---

## Aufruf-Beispiele

### Minimal (nur Dokument)

```
Führe eine KI-Diskussion über dieses Dokument:
[Dateipfad oder Text]
```

Das Skill schlägt dann Personas und Bewertungsdimensionen vor.

### Mit Personas

```
Führe eine KI-Diskussion über dieses Dokument:
[Dateipfad oder Text]

Perspektiven:
- Entwickler:in die das API benutzen muss
- Security-Reviewer:in
- Neue Teammitglieder im Onboarding
- Product Owner die Prioritäten setzen muss
- Technische Redakteur:in
```

### Mit Kriterien

```
Führe eine KI-Diskussion über dieses Dokument:
[Dateipfad oder Text]

Bewertungskriterien:
1. Verständlichkeit (20%)
2. Vollständigkeit (20%)
3. Konsistenz (15%)
4. Praxistauglichkeit (15%)
5. Trennschärfe (10%)
6. Beobachtbarkeit (10%)
7. Sprachqualität (10%)
```

### Iteration auf bestehendem Protokoll

```
Führe Runde 2 der KI-Diskussion durch.
Vorherige Diskussion: [Dateipfad zum Protokoll]
Geändertes Dokument: [Dateipfad]

Protokoll-Feedback:
- Persona "Newcomer" war zu unkritisch, bitte schärfer
- Cross-Referenzen zwischen Kapitel 3 und 5 genauer prüfen
```

---

## Hintergrund: Warum dieses Modell funktioniert

Dieses Skill basiert auf praktischer Erfahrung mit 24 Entscheidungsdokumenten und ca. 280 konkreten
Textänderungen in einem Spezifikationsprojekt. Die wichtigsten Erkenntnisse:

**Jede Persona findet einen anderen Fehlertyp.** Eine Führungskraft findet Praxisprobleme.
Eine Reviewer:in findet Inkonsistenzen. Ein Newcomer findet Jargon. Ein einzelner Prompt findet
bestenfalls ein bisschen von allem, aber nichts systematisch.

**Cross-Referenz-Erkennung ist der stärkste Fund.** Die Personas finden systematisch Probleme
ZWISCHEN Abschnitten -- z.B. ein Konzept das in Teil A definiert und in Teil B widersprüchlich
verwendet wird. Ein einzelner Prompt der Teil B isoliert bearbeitet, findet das nicht.

**Lob als Schutzmechanismus ist in der Literatur nicht beschrieben.** Multi-Agent Debate (Du et al. 2023)
und ähnliche Ansätze fokussieren auf Kritik und Korrektheit. Der Lob-Mechanismus verhindert
Verschlimmbesserung -- das versehentliche Zerstören guter Passagen während man schlechte verbessert.

**Runde 4 ist kein Nice-to-have.** In der Praxis wurden in Runde 4 neue Probleme entdeckt, die erst
durch die Änderungen entstanden sind. Personas nehmen in Runde 4 aufeinander Bezug und diskutieren
die Vorschläge -- das ist emergentes Verhalten, kein Ablesen einer Checkliste.

**Der Vorschlags-Agent als Architekt.** Der Agent aggregiert nicht nur, sondern reorganisiert.
Er verschiebt Inhalte zwischen Abschnitten, widerspricht Persona-Vorschlägen wenn sie die
Gesamtkonsistenz gefährden, und erkennt wenn eine Änderung mehr kaputt machen würde als sie verbessert.
