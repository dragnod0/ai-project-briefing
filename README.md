# AI Project Briefing

**[English](#english)** · **[Deutsch](#deutsch)**

---

## English

A rulebook you hand to an AI coding assistant at the start of a project. It defines how the AI works with you: how the
project is planned, what needs your approval, when the AI has to stop, and how results are verified. It is not tied to a
particular assistant, operating system or toolset. It covers any kind of project and has additional rules for games.

### What it covers

- **Concept first:** the AI interviews you and turns your wishes into requirements before anything is built.
- **Explicit approvals:** concept, write access, project start and each milestone. The AI stops after every milestone.
- **Honest verification:** every check is *passed*, *failed* or *not testable*. Skipped is never passed.
- **Security limits:** write boundaries, handling of secrets and third-party content, no publishing without your order.
- **Continuity:** the rules and project state are kept in files, so a new session can resume where the last one ended.
- **Game projects:** player experience goals, visual style rules, play testing and a fun and viability checkpoint.

### Files

| File | Purpose |
|---|---|
| [`briefing.md`](briefing.md) | The main briefing. Always needed. |
| [`briefing-large-projects.md`](briefing-large-projects.md) | Supplement for large projects: parallel work with several teams. |

### Getting started

1. Copy both files to a place your assistant is allowed to read.
2. Tell your assistant, for example: *"Read briefing.md. The project is called … and the goal is …"*
3. Answer its questions. There is nothing to fill in beforehand: the AI determines what it can about your environment,
   asks you for the rest in one message and then offers to save the answers in the briefing. For later projects it then only has to ask whether the saved permissions
   still apply.
4. Give approvals when it asks for them.

A briefing with saved answers, and the project files the AI creates, contain details about your environment. Check them
before you pass anything on or publish it.

The briefing is long on purpose and is read in full only once, at project start. The AI then copies the standing rules
into your project. The supplement is read only if the project is rated as large.

### Good to know

- These are instructions, **not a technical safeguard**. An AI can misread or ignore them. Use the permission settings,
  sandboxing and backups of your environment, and check what the assistant does.
- This is a **draft**. In this general form it has not yet been proven in real projects.
- It is no legal, tax or business advice.
- The German version is the original; the English version is a translation. The general and translated versions were
  prepared with AI assistance.

### License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): to the extent possible under law, dragnod0 has waived all
copyright to these files. You may use, change and share them for any purpose, without permission or credit. See
[`LICENSE`](LICENSE).

Issues and suggestions are welcome.

---

## Deutsch

Ein Regelwerk, das du einem KI-Programmierassistenten zu Projektbeginn gibst. Es legt fest, wie die KI mit dir arbeitet:
wie das Projekt geplant wird, was deine Freigabe braucht, wann die KI anhalten muss und wie Ergebnisse geprüft werden.
Es ist an keinen bestimmten Assistenten, kein Betriebssystem und keine Werkzeuge gebunden. Es gilt für jede Art von
Projekt und enthält Zusatzregeln für Spiele.

### Was darin steht

- **Erst das Konzept:** Die KI befragt dich und macht aus deinen Wünschen Anforderungen, bevor etwas gebaut wird.
- **Ausdrückliche Freigaben:** Konzept, Schreibzugriff, Projektstart und jeder Meilenstein. Nach jedem Meilenstein
  hält die KI an.
- **Ehrliche Nachweise:** Jede Prüfung ist *bestanden*, *fehlgeschlagen* oder *nicht prüfbar*. Übersprungen ist nie
  bestanden.
- **Sicherheitsgrenzen:** Schreibbereiche, Umgang mit Geheimnissen und fremden Inhalten, keine Veröffentlichung ohne
  deinen Auftrag.
- **Fortsetzbarkeit:** Regeln und Projektstand stehen in Dateien, sodass eine neue Sitzung dort weitermacht, wo die
  letzte aufgehört hat.
- **Spielprojekte:** Erlebnisziele, Regeln für den grafischen Stil, Spieltests und ein Kontrollpunkt zu Spielspaß und
  Wirtschaftlichkeit.

### Dateien

| Datei | Zweck |
|---|---|
| [`einweisung.md`](einweisung.md) | Die Haupteinweisung. Immer nötig. |
| [`einweisung-grosse-projekte.md`](einweisung-grosse-projekte.md) | Zusatz für große Projekte: Parallelarbeit mit mehreren Teams. |

### So fängst du an

1. Kopiere beide Dateien an einen Ort, den dein Assistent lesen darf.
2. Sage deinem Assistenten zum Beispiel: *„Lies einweisung.md ein. Das Projekt heißt … und das Ziel ist …“*
3. Beantworte seine Fragen. Vorab musst du nichts ausfüllen: Die KI ermittelt über deine Umgebung, was sie selbst kann,
   fragt den Rest in einer Nachricht und bietet danach an, die Antworten in der Einweisung zu speichern. Bei späteren Projekten muss sie dann nur noch fragen, ob die
   gespeicherten Erlaubnisse weiter gelten.
4. Erteile Freigaben, wenn sie darum bittet.

Eine Einweisung mit gespeicherten Antworten und die Projektdateien, die die KI anlegt, enthalten Angaben zu deiner
Umgebung. Prüfe sie, bevor du etwas weitergibst oder veröffentlichst.

Die Einweisung ist bewusst ausführlich und wird nur einmal beim Projektstart vollständig gelesen. Danach übernimmt die KI
die Dauerregeln in dein Projekt. Den Zusatz liest sie nur, wenn das Projekt als groß eingestuft wird.

### Gut zu wissen

- Das sind Anweisungen, **keine technische Absicherung**. Eine KI kann sie missverstehen oder nicht befolgen. Nutze die
  Berechtigungseinstellungen, Abschottung (Sandbox) und Sicherungen deiner Umgebung und kontrolliere, was der Assistent
  tut.
- Es ist ein **Entwurf**. In dieser allgemeinen Form ist er noch nicht in echten Projekten erprobt.
- Er ist keine Rechts-, Steuer- oder Unternehmensberatung.
- Die deutsche Fassung ist das Original, die englische eine Übersetzung. Die allgemeine und die übersetzte Fassung wurden
  mit KI-Unterstützung erstellt.

### Lizenz

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.de): dragnod0 verzichtet, soweit gesetzlich möglich,
auf alle Urheberrechte an diesen Dateien. Du darfst sie für jeden Zweck nutzen, ändern und weitergeben, ohne zu fragen
und ohne Namensnennung. Siehe [`LICENSE`](LICENSE).

Hinweise und Vorschläge sind willkommen.
