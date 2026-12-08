# CLAUDE.md

## Geheimnisse (Tresor)

- API-Tokens und Passwörter für die Arbeit (Cloudflare, GitHub, vCenter …) liegen im **Tresor**: Infisical auf dem Server stacktor, nur im Tailnet erreichbar.
- Auf stacktor: `tresor-run /ordner -- befehl` setzt die Einträge nur für diesen Befehl als Umgebungsvariablen; `tresor-run --namen /ordner` zeigt nur die Namen. Werte nie ausgeben, nie committen, nie in Logs.
- Fehlt ein Geheimnis: den Nutzer bitten, es selbst im Tresor anzulegen (Ordner und Namen nennen). **Nie** darum bitten, es ins Chat zu schreiben. Steht trotzdem eins im Chat: nicht verwenden, auf den Tresor verweisen und zum Erneuern raten.
- Cloud-Sitzungen erreichen den Tresor nicht. Arbeiten, die Geheimnisse brauchen, gehören in eine Sitzung auf stacktor.
