# Benachrichtigungen und Simple Tokens

Um Benachrichtigungen zu versenden wird die [terminal42/contao-notification_center Erweiterung](https://github.com/terminal42/contao-notification_center) benötigt.

## Simple Tokens

**Innerhalb von Benachrichtigungen sowie den Nodes (Knoteninhalten) der *Bestätigungs- und Abbruchmodule* stehen folgende einfache Token zur Verfügung:**

- `##event_*##`: Alle Variablen des Ereignisses.
- `##reg_*##`: Alle Variablen der Registrierung (dazu gehören alle Formulardaten).
- `##reg_amount##`: Die Anzahl der Personen für eine Registrierung.
- `##reg_count##`: Die jeweilige Registrierungsanzahl.
- `##reg_confirm_url##`: Die URL, mit der die Registrierung bestätigt werden kann.
- `##reg_cancel_url##`: Die URL, mit der die Registrierung storniert werden kann.
