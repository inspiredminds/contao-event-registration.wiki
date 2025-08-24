# Beispiel 2

Beispiel 2 bildet einen Registrierungskalender für beispielsweise Yogakurse ab.

Es können einzelne Kurse per Checkbox ausgewählt und dem Registrierungsformular übergeben werden oder umgekehrt, auch wieder aus dem Formular entfernt werden.

Nach Versand des Registrierungsformulars, erhält der Teilnehmer eine EMailbenachrichtigung indem ein Bestätigungslink enthalten ist.
Ob eine Registrierung bestätigt werden muss oder nicht, kann für jedes Event festgelegt werden.

<img width="875" height="590" alt="Registrierungsformular" src="https://github.com/user-attachments/assets/aa5b706d-735c-49ba-a4aa-4aca55bb407a" />


***

* [Seiten anlegen](#Seiten-anlegen)
* [Events anlegen](#Events-anlegen)
* [Registrierungskalender anlegen](#Registrierungskalender-anlegen)
* [Registrierungsformular anlegen](#Registrierungsformular-anlegen)


## Seiten anlegen

**Legen sie folgende Seiten an:**

* Eine Seite für den Registrierungskalender (enthält weiterhin den Event-Leser und das Registrierungsformular)
* Eine Seite für die Buchungsbestätigung
* Eine Seite für Stornierungen

## Event-Kalender anlegen

* Klicken sie auf Events
<img width="226" height="326" alt="events-calendar" src="https://github.com/user-attachments/assets/15f0ea09-320b-4ab1-b6fe-8838ff106e9b" />

* Dann auf "Neu" (Einen neuen Kalender erstellen)
* Titel z.B. "Kurse"
* **Weiterleitungsseite:** Wählen sie hier die Seite aus, auf der das Event-Leser-Modul eingebunden sein wird. Das Event-Leser-Modul zeigt Details zu einem Event an. In unserem Beispiel ist das Event-Leser-Modul noch nicht erstellt worden. Dies geschieht nach dem Anlegen des Event-Kalenders. Das Event-Leser-Modul soll auf der Startseite eingebunden werden. Aus diesem Grund ist hier die Weiterleitungsseite die Seite "Start":

<img width="710" height="233" alt="Screenshot 2025-08-24 202013" src="https://github.com/user-attachments/assets/4d51a241-a360-4c26-a606-85c9a05e6df1" />



## Registrierungskalender anlegen

* Klicken sie im Bereich "LAYOUT" auf "Themes" und dann auf "Frontend-Module" bearbeiten
* Klicken sie auf Neu (Neues Modul erstellen)
* Vergeben sie einen aussagekräftigen Namen (z.B. Events-Calendar (multiple))
* Vergeben sie eine Überschrift (optional)
* Bei Modultyp wählen sie "Event-Registrierungskalender"
* Wählen sie den Kalender (in diesem Beispiel ist das der Kalender "Kurse".)

<img width="880" height="487" alt="Screenshot 2025-08-24 200209" src="https://github.com/user-attachments/assets/221582e3-d355-4fbc-8b11-b485415d28f9" />

* Wählen sie das "Kalender-Template" sowie das "Modul-Template" aus. In diesem Fall ist das ein angepasstes "Kalender-Template" für einen responsiven Kalender auf Basis des _cal_event_registration_ Standard-Templates.

<img width="880" height="616" alt="Kalender-Template responsive" src="https://github.com/user-attachments/assets/196834fb-306d-4761-9ec1-ee783792b1c2" />

* "Speichern" oder "Speichern und schließen"

## Registrierungsformular anlegen

* Klicken sie im Bereich "LAYOUT" auf "Themes" und dann auf "Frontend-Module" bearbeiten
* Klicken sie auf Neu (Neues Modul erstellen)
* Vergeben sie einen aussagekräftigen Namen (z.B. "Event-Registrierungsformular (multiple module)")
* Vergeben sie eine Überschrift (optional)
* Bei Modultyp wählen sie "Event-Registrierungsformular"
* Modul-Template "mod_event_registration_form (Standard)" oder ein von ihnen erstelltes Template
* Speichern oder Speichern und schließen

## Seiten anlegen

* Seite für den Registrierungskalender und den Eventleser anlegen
Weiterleitungsseite mit dem Titel "Buchungsbestätigung"