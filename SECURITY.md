# Sicherheit

## Sicherheitsproblem melden

Bitte keine Einzelheiten in ein öffentliches Issue schreiben. Ein kurzes Issue "Sicherheitsfrage, bitte um Kontakt" im betroffenen Repository genügt. Betrifft das Problem das Original, bitte auch dort melden.

## Was geschützt ist
- Jede Route ist einer Stufe zugeordnet (öffentlich, Gerät, Ticket, Client, Benutzer, Admin). Ein Test ruft alle Routen mit jeder Rolle auf.
- Passwörter sind gehasht, Zugriffsschlüssel zufällig. Abmelden und Löschen wirken sofort.
- Captcha und Sperre nach Fehlversuchen (`captcha-threshold`, `ban-threshold`).
- Empfehlung: `/_admin` und `/api/admin` am Reverse Proxy auf eigenes Netz und VPN beschränken. Beide Pfade sind nötig, weil ein Client-Schlüssel auch an der Admin-Schnittstelle gilt.

## Bekannte Grenzen
- Geräte melden Lebenszeichen, Gerätedaten und Protokolle ohne Anmeldung. Diese Angaben sind fälschbar, Protokolle sind daher kein Beweis.
- Keine eingebaute Zwei-Faktor-Anmeldung. Möglich ist sie über einen OIDC-Anbieter.

## Prüfprotokoll

### v2.7.7 (2026-12-15)
`scripts/check`: Secret-Scan, Modulprüfung, Build, vet, Tests, govulncheck (0 erreichbare Lücken), gosec. Dazu Rechte-Test aller Routen und Browser-Test.

Ausgenommene gosec-Regeln, jeweils einzeln angesehen:

| Regel | Bewertung |
|---|---|
| G115 Ganzzahl-Umwandlung | Seitenzahlen und Datenbank-Nummern, keine Speicherzugriffe. |
| G404 schwacher Zufall | Nur eine Ziffer, die doppelte Benutzernamen unterscheidet. Passwörter und Schlüssel nutzen den sicheren Generator. |
| G402 LDAP ohne Zertifikatsprüfung | Einstellbar über `ldap.tls-verify`. |
| G704 fremde Adresse abrufen | Upload-Funktion, keine Route führt dorthin. |
| G101 fest eingebaute Zugangsdaten | Öffentliche Adressen der OAuth-Anbieter. |
