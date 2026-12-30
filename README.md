# Company Team Dashboard

Eine responsive, tabletfreundliche Team-Status-Webseite mit Discord-OAuth2-Login.

## Funktionen
- Anmeldung über Discord (nur `identify`); zusätzlich wird per Bot geprüft, ob die Person Mitglied des eingestellten Discord-Servers ist.
- Teammitglieder erscheinen nach der ersten Anmeldung automatisch
- Jedes Mitglied kann den eigenen Status setzen: Anwesend, Keine Zeit, Abwesend
- Teamübersicht mit Status-Zählern und automatischer Aktualisierung
- Admins können andere Mitglieder aus der Übersicht entfernen

## Railway Einrichtung
1. Projektdateien in ein GitHub-Repository hochladen und in Railway deployen.
2. In Railway unter **Variables** die Werte aus `.env.example` eintragen.
3. Im Discord Developer Portal unter **OAuth2** eine Redirect URL eintragen, die exakt `DISCORD_REDIRECT_URI` entspricht.
4. `DISCORD_CLIENT_ID` ist die Application ID; `DISCORD_CLIENT_SECRET` unter OAuth2 erzeugen. `DISCORD_BOT_TOKEN` ist der Bot-Token. Beide Geheimnisse nur in Railway Variables eintragen.
5. `ADMIN_DISCORD_IDS` mit der Discord-Benutzer-ID der Dashboard-Admins befüllen.
6. In Railway ein **Volume** anlegen und als Mount Path `/data` verwenden; danach `DB_PATH=/data/team-dashboard.sqlite` setzen, damit Teamdaten Deployments überstehen.
7. Deploy neu starten und die Railway-Domain öffnen.

## Sicherheit / Hinweise
- Niemals Discord Client Secret, Session Secret oder Bot Token öffentlich teilen. Der Bot muss auf dem Server sein.
- OAuth2 fragt nur `identify` ab.
- Die Teamliste enthält nur Personen, die sich mindestens einmal angemeldet haben.
- Dieses Starterprojekt speichert Status in SQLite. Für den produktiven Einsatz muss das Railway-Volume korrekt eingebunden sein.
- Standard-Express-Session-Speicher ist nur für einen kleinen privaten Start gedacht und sollte für größeren/produktiven Betrieb durch einen persistenten Session-Store ersetzt werden.
- Adminrechte werden anhand der in `ADMIN_DISCORD_IDS` eingetragenen Discord-IDs vergeben.
