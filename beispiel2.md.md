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

***

#### Navigation

* [Seiten anlegen](#Seiten-anlegen)
* [Events-Kalender anlegen](#Events-Kalender-anlegen)
* [Events-Kalender in die Webseite einbinden](#Events-Kalender-in-die-Webseite-einbinden)
* [Events anlegen](#Events-anlegen)
* [Events registrierbar machen](#Events-registrierbar-machen)
* [Registrierungskalender anlegen](#Registrierungskalender-anlegen)
* [Registrierungsformular anlegen](#Registrierungsformular-anlegen)

***

## Seiten anlegen

**Für unser Beispiel 2 benötigen wir folgende Seiten:**

<img width="870" height="152" alt="Seitenstruktur" src="https://github.com/user-attachments/assets/ca79e2b7-bf89-40bc-9007-2ca1383e024a" />

Auf der Seite "Start" werden der Kalender, der Event-Leser sowie das Registrierungsformular eingebunden

***

## Events-Kalender anlegen

> [!NOTE]
> Wie sie einen Events-Kalender und Events in Contao anlegen, ist nicht Hauptbestandteil dieses Wiki. Eine ausführliche Anleitung finden sie im [Contao Handbuch](https://docs.contao.org/manual/de/core-erweiterung/kalender/).

Unsere Beispiel Yogaschule hat einen geschützten Mitgliederbereich in dem ein Kurskalender eingebunden ist. Mitglieder können Yogakurse buchen und / oder stornieren.

***

* Wählen sie unter INHALTE -> **Events**

<img width="226" height="326" alt="events-calendar" src="https://github.com/user-attachments/assets/15f0ea09-320b-4ab1-b6fe-8838ff106e9b" />

* Dann auf **Neu** (Einen neuen Kalender erstellen)

**Kalendereinstellungen:**

<img width="896" height="699" alt="kurse" src="https://github.com/user-attachments/assets/25ce8bb1-4392-4e3e-8f8c-d127b48d0643" />

* Titel z.B. "Kurse"
* **Weiterleitungsseite:** Wählen sie hier die Seite aus, auf der das _Event-Leser-Modul_ eingebunden sein wird. 
In unserem Beispiel ist das Event-Leser-Modul noch nicht erstellt worden. [Dies geschieht in einem weiteren Schritt](#Event-Leser-anlegen). Das Event-Leser-Modul soll auf der Startseite eingebunden werden. Aus diesem Grund ist hier die Weiterleitungsseite die Seite "Start".
* Der Kalender soll für alle Besucher sichtbar sein. Im Bereich "Zugriffschutz" bleibt die Checkbox "Kalender schützen" leer.
* Kommentare bleiben deaktiviert (Checkbox leer)
* **Registrierung**: 
   * Tragen sie hier die Weiterleitungsseite wo das Modul zur Verarbeitung von **Bestätigungen für Registrierungen** eingebunden ist. Andernfalls wird die Weiterleitungsseite des Kalenders benutzt.
   * Tragen sie hier die Weiterleitungsseite wo das Modul zur Verarbeitung von **Stornierungen für Registrierungen** eingebunden ist. Andernfalls wird die Weiterleitungsseite des Kalenders benutzt.

In unserem Fall sind das die zu [zu Anfang angelegten Seiten](#Seiten-anlegen) "Buchungsbestätigung" sowie "Stornierungsbestätigung".

***

## Events-Kalender in die Webseite einbinden

In unserem Beispiel ist der Events-Kalender auf der Startseite eingebunden.

* Wählen sie "Artikel"

<img width="226" height="326" alt="Inhaltselement Artikel" src="https://github.com/user-attachments/assets/6555c537-72fa-4855-8658-2f8f3c8b35a6" />

* Öffnen sie einen Artikel auf der Startseite zur Bearbeitung

<img width="1180" height="394" alt="Artikel bearbeiten" src="https://github.com/user-attachments/assets/f187b3af-a9c9-4179-b372-112865ee5dac" />

* Erstellen sie ein neues Inhaltselement

<img width="890" height="358" alt="Neues Inhaltselement erstellen" src="https://github.com/user-attachments/assets/241f5c38-9b75-4977-a2e7-a34bc73f3847" />

* Als Elementtyp nehmen sie "Modul"
* Unter "Modul" wählen sie den Events-Calendar aus
* **Speichern** oder **Speichern und schließen**

<img width="790" height="810" alt="Events-Kalender Eigenschaften" src="https://github.com/user-attachments/assets/64b09baf-7b50-4a17-95b1-6dada8be57fd" />

* Auf der Startseite ist nun der Kalender eingebunden

<img width="1186" height="389" alt="Eingebundener Events-Kalender auf der Webseite" src="https://github.com/user-attachments/assets/ed26effa-a001-4268-883f-c572788fd9e4" />

* Ausgabe im Frontend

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

***

## Registrierungsformular anlegen

* Klicken sie im Bereich "LAYOUT" auf "Themes" und dann auf "Frontend-Module" bearbeiten
* Klicken sie auf Neu (Neues Modul erstellen)
* Vergeben sie einen aussagekräftigen Namen (z.B. "Event-Registrierungsformular (multiple module)")
* Vergeben sie eine Überschrift (optional)
* Bei Modultyp wählen sie "Event-Registrierungsformular"
* Modul-Template "mod_event_registration_form (Standard)" oder ein von ihnen erstelltes Template
* **Speichern** oder **Speichern und schließen**