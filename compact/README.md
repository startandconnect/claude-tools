# compact

Ein Mod für Claude Code, der lange Sessions billig hält. Teil von [claude-tools](../README.md).

Claude Code merkt sich den Chat in einem Cache, im Abo eine Stunde lang. Ist der Cache kalt oder der Kontext voll, liest die nächste Nachricht den ganzen Chat zum vollen Preis neu ein. compact zeigt dir, wie es steht. Bevor der Cache abläuft, lässt er den Chat seinen Stand sichern und komprimiert ihn dann.

## Was er tut

**Band über dem Eingabefeld**
- **Kontext:** wie viel jede Nachricht gerade einliest, im Verhältnis zum Fenster des Modells. Ab 70 % in Warnfarbe.
- **Cache:** die Restzeit ab dem Ende der letzten Antwort. Im Abo ist das eine Stunde, mit API-Schlüssel fünf Minuten. Danach steht dort, wie viele Tokens die nächste Nachricht neu einliest.
- **Nutzung:** die Auslastung der 5-Stunden- und der Wochengrenze, ab 80 % in Warnfarbe.

**Automatik**, in jeder Session an:
- **50 Minuten nach der letzten Antwort** schickt der Mod einen Prompt zum Session-Abschluss. Der Chat sichert seinen Stand (Erledigtes, Offenes, nächste Schritte, Entscheidungen) und setzt jede Aufgabe auf den echten Status. Fertig heißt erledigt, alles andere wird mit Datum zurückgestellt. Diesen Pflichtschritt kannst du [abschalten oder durch einen eigenen Text ersetzen](#einstellungen).
- **55 Minuten nach der letzten Antwort** folgt der Compact (komprimieren, nicht leeren), noch mit warmem Cache.
- **Bei 95 % Kontext** sichert der Chat nach dem laufenden Durchgang seinen Stand und komprimiert sich sofort.
- **Neue Nachricht:** Jede Nachricht von dir oder einem anderen Chat setzt die Uhr zurück. Wer arbeitet, wird nicht komprimiert.
- **Neustart durch die Desktop-App:** Die App beendet ruhende Chats manchmal selbst. Startet sie einen Chat ohne neue Nachricht neu und war der Abschluss überfällig, holt der Mod Abschluss und Compact nach.

## Mit Atlas

Der Abschluss-Prompt schickt den gesicherten Stand und den Status der Aufgaben nach [Atlas](https://startandconnect.com/atlas), wenn dein Projekt mit Atlas verbunden ist. Dort siehst du nach jedem Compact, was erledigt ist, was offen ist und wie es weitergeht, auch über mehrere Chats hinweg. Ohne Atlas landet der Stand dort, wo dein Projekt Aufgaben und Notizen führt, zum Beispiel in Dateien im Repo.

## Installieren

**Mit einem Prompt (empfohlen):** Kopiere den Text aus [INSTALL-PROMPT.md](INSTALL-PROMPT.md) in einen Chat mit Claude Code. Das geht in der Desktop-App und im Terminal. Claude lädt die ZIP-Datei herunter und legt den Mod nach `~/.claude/skills/compact`. Claude Code lädt Mods aus diesem Ordner von selbst. Du brauchst also keinen Befehl mit Schrägstrich, keinen Marketplace und keine Einstellung. Der Mod ist ab dem nächsten neuen Chat aktiv. Ein Update ist derselbe Prompt noch einmal.

**Von Hand:** [compact.zip](https://github.com/startandconnect/claude-tools/releases/latest/download/compact.zip) herunterladen und entpacken. Dann den Ordner `compact/compact` nach `~/.claude/skills/compact` kopieren, mit dem versteckten Ordner `.claude-plugin`. Ist `CLAUDE_CONFIG_DIR` gesetzt, gehört er stattdessen nach `$CLAUDE_CONFIG_DIR/skills/compact`.

**Über den Plugin-Katalog (Terminal):**

```
/plugin marketplace add startandconnect/claude-tools
/plugin install compact@claude-tools
/reload-plugins
```

**Nur für einen Arbeitsordner (Terminal):** Die beiden ersten Wege gelten für alle deine Chats auf dem Rechner. Soll der Mod nur in einem Ordner laufen, installierst du ihn im Arbeitsordner über den Plugin-Katalog mit `--scope local`:

```
claude plugin marketplace add startandconnect/claude-tools --scope local
claude plugin install compact@claude-tools --scope local
```

Das trägt den Mod nur in `<arbeitsordner>/.claude/settings.local.json` ein. Diesen Weg nimmt das Starterkit von Start & Connect, weil es nie global schreibt. Arbeitest du mit dem Starterkit, folge dessen Anleitung und lege den Mod nicht zusätzlich nach `~/.claude/skills/compact`.

Nutze nur einen dieser Wege, sonst läuft der Mod doppelt.

## Einstellungen

Ab Version 1.2.0 lässt sich die Automatik einstellen. Das geht in Claude Code unter `/config`, bei den Zeilen von compact. Alternativ trägst du die Werte in `settings.json` unter `pluginConfigs` ein: für die Installation per Prompt oder von Hand unter `"compact@skills-dir"`, für den Plugin-Katalog unter `"compact@claude-tools"`, jeweils in `options`. Gelesen wird die `settings.json` in deinem Claude-Konfigordner, nicht die eines Projekts. Ein leeres Feld bedeutet: Standard.

| Feld | Standard | Was es tut |
|---|---|---|
| `rootDir` | leer | Die Automatik läuft nur in Chats in diesem Ordner oder darunter, zum Beispiel `~/projekte`. Ist das Feld leer, läuft sie in jedem Chat. Das Band erscheint immer. |
| `checkpointGuide` | leer | Wo steht, wie der Chat beim Abschluss seinen Stand sichert, zum Beispiel ein Playbook in Atlas oder eine Datei im Projekt. Der Abschluss-Prompt verweist zusätzlich zur eingebauten Anweisung darauf. |
| `checkpointPrompt` | leer | Ein eigener Text ersetzt die eingebaute Anweisung zum Sichern, auch den Pflichtschritt zum Aufgabenstatus. Der Hinweis auf Zeit und Compact bleibt. |
| `taskStatusStep` | `true` | Der Pflichtschritt zum Aufgabenstatus: Beim Abschluss setzt der Chat den Status jeder Aufgabe dieser Session und stellt Offenes zurück. Mit `false` verlangt der Abschluss-Prompt das nicht. Den Stand sichert der Chat trotzdem. Ab 1.3.0. |
| `taskStatusText` | leer | Ein eigener Text ersetzt nur den Pflichtschritt, der Rest des Abschluss-Prompts bleibt. Ab 1.3.0. |
| `checkpointMinutes` | 50 | So viele Minuten nach der letzten Antwort kommt der Abschluss-Prompt. Erlaubt sind 1 bis 57. |
| `compactMinutes` | 55 | So viele Minuten nach der letzten Antwort kommt der Compact. Der Wert muss unter 60 liegen und mindestens 2 Minuten nach dem Abschluss. |
| `contextPercent` | 95 | Ab diesem Kontextstand sichert der Chat seinen Stand und komprimiert sich sofort. Erlaubt sind 50 bis 99. |

Ungültige Zahlen ersetzt der Mod durch den Standard. Gleiches gilt, wenn der Compact nicht nach dem Abschluss läge. Dann gelten für beide Zeiten die Standards. Ein Beispiel:

```json
"pluginConfigs": {
  "compact@claude-tools": {
    "options": {
      "rootDir": "~/projekte",
      "checkpointGuide": "Playbook automatisch-arbeiten, Seite sitzungs-sicherung.md, Abschnitt „Was der Chat beim Sichern tut“"
    }
  }
}
```

**Routine-Chats, die keine Aufgaben schließen oder verschieben sollen:** Schalte den Pflichtschritt ab, hier für die Installation per Prompt:

```json
"pluginConfigs": {
  "compact@skills-dir": {
    "options": { "taskStatusStep": false }
  }
}
```

Oder ersetze ihn durch deinen eigenen Text:

```json
"options": { "taskStatusText": "Ändere keinen Aufgabenstatus. Schreib offene Punkte als Kommentar an die Aufgabe." }
```

Die Einstellungen gelten ab dem nächsten neuen Chat. Was gilt, zeigt `/session-automatik`.

## Befehle

- `/session-automatik` zeigt den Stand.
- `/session-automatik aus` und `/session-automatik an` schalten die Automatik für die laufende Session aus und wieder ein.
- `/session-automatik test` startet einen Testlauf: Abschluss nach 2 Minuten, Compact gleich danach.
- `/cache-anzeige` blendet das Band aus oder ein.

## Was er bewusst nicht tut

- Er leert nie einen Chat (kein Clear), er komprimiert nur.
- Er schickt nichts ins Netz und liest keine Schlüssel.
- Läuft gerade ein Turn oder steht ein Entwurf im Eingabefeld, wartet er.
- Ein Compact verliert Einzelheiten. Was der Chat behalten soll, sichert er deshalb vorher selbst.

## Umstieg von cache-context

Bis Version 1.0.0 hieß der Mod cache-context. Hast du ihn so installiert, entferne ihn zuerst mit `/plugin uninstall cache-context@claude-tools`, dann `/plugin marketplace update claude-tools` und `/plugin install compact@claude-tools`. Lief er nur in einem Arbeitsordner, hängst du an jeden dieser Befehle `--scope local` an.

## Entfernen

Den Ordner `~/.claude/skills/compact` löschen und einen neuen Chat öffnen. Über den Plugin-Katalog installiert: `/plugin uninstall compact@claude-tools`, nur für einen Arbeitsordner installiert: `claude plugin uninstall compact@claude-tools --scope local` im Arbeitsordner.

## Änderungen

Was sich je Version geändert hat, steht in [CHANGELOG.md](CHANGELOG.md).

## Lizenz

MIT, siehe [LICENSE](../LICENSE).
