# Änderungen an compact

## 1.3.0

- Neu: Der Pflichtschritt zum Aufgabenstatus im Abschluss-Prompt lässt sich mit `taskStatusStep: false` abschalten oder mit `taskStatusText` durch einen eigenen Text ersetzen. Ohne Einstellung bleibt alles wie in 1.2.0.
- `/session-automatik` zeigt, ob der Pflichtschritt gilt.
- README korrigiert: Bei der Installation per Prompt oder von Hand gehören die Einstellungen in `settings.json` unter `"compact@skills-dir"`. Unter `"compact"`, wie es bisher dort stand, wirken sie nicht.

## 1.2.0 (16.11.2026)

- Neu: Einstellungen für Grundordner (`rootDir`), Anleitung zum Sichern (`checkpointGuide`), eigenen Abschluss-Prompt (`checkpointPrompt`), Zeiten (`checkpointMinutes`, `compactMinutes`) und Kontextgrenze (`contextPercent`).

## 1.1.0 (28.10.2026)

- Der Mod heißt jetzt compact, vorher cache-context.

## 1.0.0 (27.10.2026)

- Erste Fassung unter dem Namen cache-context.
