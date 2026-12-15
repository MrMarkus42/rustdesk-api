# Änderungen gegenüber dem Original

Basis: lejianwen/rustdesk-api v2.7 (dort seit September 2025 keine neuen Versionen).

## v2.7.7
- Go 1.27.5, golang.org/x/net 0.64, go-jose 4.1.6: behebt 9 von govulncheck als erreichbar gemeldete Lücken.
- Ausnahme von der eigenen 14-Tage-Regel: Go 1.27.5 und x/net 0.64 (beide 2026-12-08) sowie das davon verlangte x/crypto 0.60 (2026-12-04), weil sie die Korrekturen enthalten.
- Admin-Oberfläche: terser 5.51.4 (nur Build-Werkzeug).
- `scripts/check`, `CHANGES.md` und `SECURITY.md` eingeführt.

## v2.7.6
- 13 Sicherheitskorrekturen aus offenen Vorschlägen beim Original: Server-Befehle nur für Admins, Gerätekennung nicht mehr ohne Anmeldung änderbar, Abmelden entwertet den Schlüssel, strengere Prüfungen bei OAuth und LDAP.
- `go.sum` im Repository, Prüfung der Module beim Bauen.

## v2.7.5
- Clients bleiben angemeldet, solange sie genutzt werden. Ungenutzt läuft eine Anmeldung nach 30 Tagen ab.

## Dauerhafte Abweichungen
- Eigener Web-Client statt des kompilierten Web-Clients des Originals.
- Weitergeleitete Adressen werden nur von eingetragenen Proxys akzeptiert (`trust-proxy`).
- Zufällige Zugriffsschlüssel, keine Verzeichnisauflistung, Standardsprache Englisch, Oberfläche auch auf Deutsch.
- `web-sso` bleibt eingeschaltet, anders als in einem übernommenen Vorschlag.
