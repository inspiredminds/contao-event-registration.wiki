# Beispiel 2

[Direkt zur Navigation springen](#navigation)

## Screenshots

Mitglieder markieren die gewünschten Kurse und übergeben diese mit "Weiter" an das Registrierungsformular:

<img width="1000" height="650" alt="Registrierungskalender" src="https://github.com/user-attachments/assets/0c5d3884-81fa-455f-9214-708590793ac0" />

<img width="1000" height="723" alt="Screenshot 2025-08-19 180023" src="https://github.com/user-attachments/assets/abb392ed-74a2-4281-831c-50d615c21a6c" />

***

Im Mitgliederbereich werden registrierte Kurse angezeigt:

<img width="1000" height="372" alt="Registrierte Kurse im Mitgliederbereich" src="https://github.com/user-attachments/assets/1b99d731-2414-411d-a4ce-371da719205e" />

***

Das Mitglied erhält eine EMail mit Bestätigungslink:

<img width="882" height="204" alt="EMail mit Bestätigungslink" src="https://github.com/user-attachments/assets/b55c4a63-3fe0-4185-a20f-a09bdd4ce9f1" />

Nachdem Klick auf den Bestätigungslink werden die Kurse registriert. In der Frontendansicht verschwindet der Bestätigen-Button.

<img width="1000" height="368" alt="Registrierte Kurse im Mitgliederbereich nach Bestätigung" src="https://github.com/user-attachments/assets/10007037-7b07-46f6-bb2d-930536323f35" />


***

Administratoren können die Registrierungen im Backend einsehen und bearbeiten

<img width="1000" height="658" alt="Screenshot 2025-08-19 181805" src="https://github.com/user-attachments/assets/a14d48d3-34ff-4bb9-aef3-a45abee67c00" />


<img width="1000" height="166" alt="Screenshot 2025-08-19 182102" src="https://github.com/user-attachments/assets/cbc887e1-8692-4302-9662-a80ebd908aa2" />


<img width="1000" height="470" alt="Screenshot 2025-08-19 184144" src="https://github.com/user-attachments/assets/5a9cf11e-fce1-476b-a16e-ed86fe6a772e" />


<img width="875" height="590" alt="Registrierungsformular" src="https://github.com/user-attachments/assets/aa5b706d-735c-49ba-a4aa-4aca55bb407a" />


***

#### Navigation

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