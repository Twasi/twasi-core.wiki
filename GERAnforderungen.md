# Technische Anforderungen an Plugins
Damit dein Plugin in unserer Infrastruktur ohne Probleme funktioniert muss dein Plugin einige Anforderungen erfüllen:

## plugin.yml
- Enthält ein korrektes Main-Attribut
- Enthält einen eindeutigen (unique) Namen
- Enthält ein Author-Attribut
- Enthält eine Liste von Permissions
- Enthält eine Liste von Commands

## Logging
- Der TwasiLogger wird verwendet. Aktionen auf User-Level dürfen höchstens als "debug" geloggt werden.

## Permissions
- Das integrierte Permissionsystem wird verwendet.

## Übersetzungen
- Das Übersetzungssystem wird für alle Texte verwendet, die im Twitch-Chat ausgegeben werden.
- Übersetzungen sind mindestens in Deutsch oder Englisch vorhanden.