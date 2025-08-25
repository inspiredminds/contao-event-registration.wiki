# Beispiel 1

[Direkt zur Navigation springen](#navigation)

## Screenshots

**Beispiel 1** bildet einen typischen Veranstaltungskalender ab, der registrierbare und nicht registrierbare Veranstaltungen (Events) enthalten kann.

Bei Klick auf ein beliebiges Event werden Details dieses Events angezeigt. 

Handelt es sich um ein registrierbares Event, erscheint ausserdem das Registrierungsformular.

<img width="870" height="436" alt="Kalender mit registrierbaren und nichtregistrierbaren Events" src="https://github.com/user-attachments/assets/6b435dd0-fae3-4262-9b8e-4c7641007c8a" />

<img width="870" height="425" alt="Screenshot 2025-08-16 215022" src="https://github.com/user-attachments/assets/10005eef-a303-4c50-80c3-8ca63038c96c" />

<img width="870" height="567" alt="Screenshot 2025-08-16 214718" src="https://github.com/user-attachments/assets/5ca44919-b433-4af0-8767-317696124054" />

***

### Navigation

* [Seiten anlegen](#Seiten-anlegen)
* [Events-Kalender anlegen](#Events-Kalender-anlegen)
* [Events anlegen](#Events-anlegen)
* [Events registrierbar machen](#Events-registrierbar-machen)
* [Events-Kalender-Modul anlegen](#Events-Kalender-Modul-anlegen)
* [Events-Kalender-Modul in die Webseite einbinden](#Events-Kalender-Modul-in-die-Webseite-einbinden)
* [Anlegen eines Event-Registrierungsformulars als Frontend-Modul](#Anlegen-eines-Event-Registrierungsformulars-als-Frontend-Modul)
* [Anlegen eines Event-Registrierungsformulars mit dem Contao-Formulargenerator](#Anlegen-eines-Event-Registrierungsformulars-mit-dem-Contao-Formulargenerator) 
* [Feld für eine benutzerdefinierte Teilnehmerzahl hinzufügen](#Feld-für-eine-benutzerdefinierte-Teilnehmerzahl-hinzufügen) 
* [Anlegen eines Event-Lesers](#Anlegen-eines-Event-Lesers)
* [Event-Leser in die Startseite einbinden](#Event-Leser-in-die-Startseite-einbinden)
* [Registrierungsformular in die Webseite einbinden](#Registrierungsformular-in-die-Webseite-einbinden)
* [Ausgaben im Frontend](#Ausgaben-im-Frontend)


***

## Seiten anlegen

**Für unser Beispiel benötigen wir folgende Seiten:**

<img width="870" height="152" alt="Seitenstruktur" src="https://github.com/user-attachments/assets/ca79e2b7-bf89-40bc-9007-2ca1383e024a" />

Auf der Seite "Start" werden der Kalender, der Event-Leser sowie das Registrierungsformular eingebunden

***

## Events-Kalender anlegen

Unsere Beispiel Yogaschule hat einen Events-Kalender mit diversen Events (registrierbar und nicht registrierbaren Veranstaltungen) auf seiner Startseite eingebunden.

> [!NOTE]
> Wie sie einen Events-Kalender und Events in Contao anlegen, ist nicht Hauptbestandteil dieses Wiki. Eine ausführliche Anleitung finden sie im [Contao Handbuch](https://docs.contao.org/manual/de/core-erweiterung/kalender/).

***

* Wählen sie unter INHALTE -> **Events**

<img width="226" height="326" alt="events-calendar" src="https://github.com/user-attachments/assets/ac36703f-211c-4f86-bc5d-95d689b928fe" />

* Dann auf **Neu** (Einen neuen Kalender erstellen)

**Kalendereinstellungen:**

<img width="896" height="699" alt="Kalendereinstellungen" src="https://github.com/user-attachments/assets/cfbcad54-3245-40a8-b82a-d3a64c8c63cb" />

* **Titel** z.B. "Events (single)"
* **Weiterleitungsseite:** Wählen sie hier die Seite aus, auf der das _Event-Leser-Modul_ eingebunden sein wird. 
In unserem Beispiel ist das Event-Leser-Modul noch nicht erstellt worden. [Dies geschieht in einem weiteren Schritt](#Event-Leser-anlegen). Das Event-Leser-Modul soll auf der Startseite eingebunden werden. Aus diesem Grund ist hier die Weiterleitungsseite die Seite "Start".
* Der Kalender soll für alle Besucher sichtbar sein. Im Bereich "Zugriffschutz" bleibt die Checkbox "Kalender schützen" leer.
* Kommentare bleiben deaktiviert (Checkbox leer)
* **Registrierung**: 
   * Tragen sie hier die Weiterleitungsseite wo das Modul zur Verarbeitung von **Bestätigungen für Registrierungen** eingebunden ist. Andernfalls wird die Weiterleitungsseite des Kalenders benutzt.
   * Tragen sie hier die Weiterleitungsseite wo das Modul zur Verarbeitung von **Stornierungen für Registrierungen** eingebunden ist. Andernfalls wird die Weiterleitungsseite des Kalenders benutzt.

In unserem Fall sind das die zu [zu Anfang angelegten Seiten](#Seiten-anlegen) "Buchungsbestätigung" sowie "Stornierungsbestätigung".

***

## Events anlegen

Legen sie in dem soeben erstellten Events-Kalender ihre Events an

<img width="861" height="528" alt="events" src="https://github.com/user-attachments/assets/e707e0ea-5310-473e-a57d-27d85719ba8a" />

***

## Events registrierbar machen

* In den Eigenschaften eines Events befindet sich der Bereich **"Registrierung"**. 
* Aktivieren sie hier die Checkbox "Registrierung erlauben".
* Als Registrierungsformular wählen sie das zuvor erstellte Event-Registrierungsformular.
* Geben sie die _minimale_ und / oder _maximale Teilnehmeranzahl_ an (beide Angaben sind optional)
* Fügen sie ein Datum und eine Uhrzeit für das _Ende der Registrierung_ hinzu (optionale Angabe)
* Fügen sie ein Datum und eine Uhrzeit für das _Ende der Stornierung_ hinzu (optionale Angabe)-
* Setzen sie den Haken bei _Bestätigung erforderlich_ falls der Teilnehmer eine Benachrichtigung per E-Mail erhalten soll, in der er die Registrierung per Bestätigungslink erst bestätigen muss.
* Setzen sie den Haken bei _Warteliste aktivieren_ falls der Teilnehmer auf die Warteliste gesetzt werden soll, falls das Event ausgebucht ist (Angabe im Feld _Maximale Anzahl_ ist erreicht).
* Geben sie die Benachrichtigung für den Teilnehmer an, sobald dieser von der Warteliste auf die reguläre Liste vorrückt.

<img width="868" height="482" alt="registrierung-erlauben" src="https://github.com/user-attachments/assets/dd4e4e90-f249-4528-a81a-04f138c7fc16" />

## Events-Kalender-Modul anlegen

* Wählen sie unter LAYOUT -> Themes

<img width="234" height="129" alt="Layout Themes" src="https://github.com/user-attachments/assets/17083e06-6c32-42ec-84ee-9864d74c6761" />


* Wählen sie nun "Frontend-Module des Themes bearbeiten"

<img width="933" height="240" alt="Frontend-Module des Themes bearbeiten" src="https://github.com/user-attachments/assets/379c42f1-b0ae-4981-a6db-092f0f8e6070" />

* **Neu** (Ein neues Modul erstellen)
* Füllen sie die Felder nach ihren Wünschen
* Wählen sie im Bereich **Kalender** den unter [Events-Kalender anlegen](#Events-Kalender-anlegen) erstellten Kalender "Events (single)" aus

<img width="900" height="644" alt="Eigenschaften des neuen Moduls" src="https://github.com/user-attachments/assets/90e26374-7587-4020-ac4b-084fb1c204d9" />

<img width="900" height="478" alt="Screenshot 2025-08-25 211322" src="https://github.com/user-attachments/assets/492598db-a601-44b3-96f6-1c912740b126" />

* **Speichern** nicht vergessen

***

## Events-Kalender-Modul in die Webseite einbinden

In unserem Beispiel ist der Events-Kalender "Events (single)" auf der Startseite eingebunden.

* Wählen sie "Artikel"

<img width="226" height="326" alt="Inhaltselement Artikel" src="https://github.com/user-attachments/assets/6555c537-72fa-4855-8658-2f8f3c8b35a6" />

* Öffnen sie einen Artikel auf der Startseite zur Bearbeitung

<img width="1180" height="394" alt="Artikel bearbeiten" src="https://github.com/user-attachments/assets/f187b3af-a9c9-4179-b372-112865ee5dac" />

* Erstellen sie ein neues Inhaltselement

<img width="890" height="358" alt="Neues Inhaltselement erstellen" src="https://github.com/user-attachments/assets/241f5c38-9b75-4977-a2e7-a34bc73f3847" />

* Als Elementtyp nehmen sie "Modul"
* Unter "Modul" wählen sie den "Events-Calendar (single)" aus
* Speichern (Speichern und schließen)

<img width="790" height="810" alt="Events-Kalender Eigenschaften" src="https://github.com/user-attachments/assets/64b09baf-7b50-4a17-95b1-6dada8be57fd" />

* Auf der Startseite ist nun der Events-Kalender "Events (single)" eingebunden

<img width="1186" height="389" alt="Eingebundener Events-Kalender auf der Webseite" src="https://github.com/user-attachments/assets/ed26effa-a001-4268-883f-c572788fd9e4" />

* Ausgabe im Frontend

<img width="989" height="319" alt="Events-Kalender Ausgabe im Frontend" src="https://github.com/user-attachments/assets/d6f8f3a4-ec33-46d4-9d18-66393180215a" />

***

## Anlegen eines Event-Registrierungsformulars als Frontend-Modul

**Dieses Registrierungsformular wird nur auf der Website angezeigt, wenn ein registrierbares Event ausgewählt ist.**

> [!NOTE]
> Die Nutzung eines Event-Registrierungsformulars als **Modul** ist notwendig, wenn sie **registrierbare und nicht registrierbare** Events in einem Events-Kalender haben. Ansonsten gibt es eine Fehlermeldung, wenn sie ein nichtregistrierbares Event auswählen und registrieren möchten (bei Nutzung eines mit dem Contao-Formulargenerator erstellten Formulars)

* Klicken sie im Bereich "LAYOUT" auf "Themes" und dann auf "Frontend-Module" bearbeiten

<img width="234" height="129" alt="Themes" src="https://github.com/user-attachments/assets/9680d000-9995-4256-aea4-f4eb609dc3cf" />

<img width="928" height="244" alt="Frontend-Module bearbeiten" src="https://github.com/user-attachments/assets/b77812ca-b2fd-4b89-b84d-38f0e2d37663" />

* Klicken sie auf **Neu** (Neues Modul erstellen)
* Vergeben sie einen aussagekräftigen Namen (z.B. "Event-Registrierungsformular (single module)")
* Vergeben sie eine Überschrift (optional)
* Bei **Modultyp** wählen sie "Event-Registrierungsformular"
* Modul-Template "mod_event_registration_form (Standard)" oder ein von ihnen erstelltes Template
* **Speichern** oder **Speichern und schließen**

<img width="933" height="792" alt="Eigenschaften Event-Registrierungsformular" src="https://github.com/user-attachments/assets/0b97d971-cb51-4d5d-8e20-1922e5f11b55" />

***

## Anlegen eines Event-Registrierungsformulars mit dem Contao-Formulargenerator

**Dieses Registrierungsformular wird immer angezeigt auch wenn ein Event nicht registrierbar ist.**

> [!NOTE]
> Die Nutzung eines Event-Registrierungsformulars aus dem Contao-Formulargenerator ist möglich, wenn sie **ausschließlich registrierbare** Events in ihrem Events-Kalender befinden. Dieses Formular ist immer auf der Seite sichtbar.

Erstellen sie im Contao-Formulargenerator ein Registrierungsformular nach ihren Wünschen.

<img width="226" height="326" alt="Contao Formulargenerator" src="https://github.com/user-attachments/assets/249ed1a7-ef4c-430d-a0e6-28cf7c944fe6" />


<img width="800" height="310" alt="registrierungsformular-single" src="https://github.com/user-attachments/assets/d3e8e07f-92ee-492b-b3ab-979dc586e214" />


**Einfaches Event-Registrierungsformular mit den Feldern:**

* Textfeld (firstname)
* Textfeld (lastname)
* Textfeld (email)
* Sicherheitsfrage
* Absendefeld

<img width="679" height="286" alt="formularfelder" src="https://github.com/user-attachments/assets/ebc5f9ab-6a1c-45c1-a0dd-6b88da3ec57f" />

***

## Feld für eine benutzerdefinierte Teilnehmerzahl hinzufügen (optional) 

> [!NOTE]
> nur möglich bei Nutzung eines mit dem Contao-Formulargenerator erstellten Registrierungsformulars

Standardmäßig wird für jede Anmeldung eine Person angenommen. Es ist jedoch auch möglich, dem Teilnehmer, der sich für eine Veranstaltung anmeldet, die Anzahl der Personen für diese Anmeldung selbst zu überlassen. Fügen sie dazu ein neues Textfeld (vorzugsweise mit numerischer Validierung) mit dem Feldnamen `amount` in das Formular ein. Dadurch wird die Standardanzahl überschrieben und die Gesamtzahl der Anmeldungen erhöht sich ebenfalls um diesen Betrag.

<img width="703" height="355" alt="nummerische-pruefung" src="https://github.com/user-attachments/assets/39f67dd2-4410-4aec-9b74-5c1a4fc5c00a" />


**Erweitertes Registrierungsformular mit den Feld (amount):**

* Textfeld (firstname)
* Textfeld (lastname)
* Textfeld (email)
* Textfeld (amount)
* Sicherheitsfrage
* Absendefeld

<img width="688" height="349" alt="formularfelder-mit-anzahl-teilnehmer" src="https://github.com/user-attachments/assets/aa6468b2-b5ce-443f-8b02-ff3b8e144f55" />

***

## Event-Leser anlegen

* Klicken auf "Themes"

<img width="234" height="129" alt="Themes" src="https://github.com/user-attachments/assets/7d51a848-1940-48c6-926e-67983f85807b" />

* Frontend-Module bearbeiten
* "Neu" (Ein neues Modul erstellen)

* Vergeben sie einen Titel
* Vergeben sie eine Überschrift (optional)
* "Modultyp" ist **Eventleser**
* "Kalender" ist der zuvor oben angelegte Kalender "Events (single)"
* Füllen sie die weiteren Felder nach ihren Bedürfnissen aus

<img width="829" height="880" alt="event-leser-eigenschaften" src="https://github.com/user-attachments/assets/27614ad9-896c-4356-a777-1ed01bb67526" />

***

## Event-Leser in die Startseite einbinden

In unserem Beispiel wird der **Event-Leser** nach dem **Events-Kalender** auf der Startseite eingebunden.

* Wählen sie "Artikel"

<img width="226" height="326" alt="Inhaltselement Artikel" src="https://github.com/user-attachments/assets/6555c537-72fa-4855-8658-2f8f3c8b35a6" />

* Öffnen sie einen Artikel auf der Startseite zur Bearbeitung

<img width="1180" height="394" alt="Artikel bearbeiten" src="https://github.com/user-attachments/assets/f187b3af-a9c9-4179-b372-112865ee5dac" />

* Erstellen sie ein neues Inhaltselement
* Fügen sie das Elemement nach dem Events-Kalender Element ein


<img width="883" height="411" alt="Event-Leser nach Events-Kalender einfügen" src="https://github.com/user-attachments/assets/081bed4c-bc65-4779-845b-6acc30a9a867" />

* Als Elementtyp nehmen sie "Modul"
* Unter "Modul" wählen sie den "Event-Leser" aus
* Speichern (Speichern und schließen)

<img width="498" height="749" alt="Eigenschaften des Event-Lesers" src="https://github.com/user-attachments/assets/de4fc836-7233-408a-8516-ea88ca89ce82" />

* Events-Kalender und Event-Leser Module auf der Startseite

<img width="884" height="519" alt="Events-Kalender und Event-Leser Module auf der Startseite" src="https://github.com/user-attachments/assets/2ae38520-386f-4efc-9fb5-db844735b16e" />

* Ausgabe des Events-Kalender und Event-Leser Moduls auf der Startseite
* Bei Klick auf ein Event im Kalender werden die Event-Details unter dem Kalender ausgegeben

<img width="986" height="612" alt="Events-Kalender und Details eines Events" src="https://github.com/user-attachments/assets/0d8877f0-23b8-4258-848f-5d3a32cd082a" />

***

## Registrierungsformular in die Webseite einbinden

Es folgt die Einbindung des Registrierungsformulars unter dem Event-Leser.
Die Registrierung bezieht sich immer auf das im Kalender angeklickte Event. In diesem Beispiel wäre dass das "Event-12".

* Wählen sie "Artikel"

<img width="226" height="326" alt="Inhaltselement Artikel" src="https://github.com/user-attachments/assets/6555c537-72fa-4855-8658-2f8f3c8b35a6" />

* "Neu" (Neues Inhaltselement nach dem "Event-Leser" einfügen

<img width="1261" height="442" alt="Neues Element nach dem Event-Leser einfügen" src="https://github.com/user-attachments/assets/26cf9dee-28d7-43d1-a7b4-13aecaf676af" />

* Modultyp: Formular
* Das oben erstellte Event-Registrierungsformular auswählen
* Speichern (Speichern und schließen)

<img width="702" height="798" alt="Event-Registrierungsformular" src="https://github.com/user-attachments/assets/7b79629f-25cd-4bb2-a13e-059624d04d65" />


<img width="1062" height="483" alt="Inhalstelemente Events-Kalender, Event-Leser und Registrierungsformular" src="https://github.com/user-attachments/assets/3d7f7259-918f-4b9e-96b7-862c38a34825" />

***

## Ausgaben im Frontend

### Events-Kalender und Detailansicht eines nicht buchbaren Events (das Registrierungsformular wird **nicht** angezeigt)

<img width="1120" height="667" alt="Events-Kalender und Detailansicht eines nicht buchbaren Events" src="https://github.com/user-attachments/assets/3f4088db-336b-4453-92c7-5f6f9d10606d" />


### Events-Kalender und Detailansicht eines buchbaren Events (das Registrierungsformular für dieses Event **wird angezeigt**)

<img width="967" height="995" alt="Events-Kalender und Detailansicht eines buchbaren Events" src="https://github.com/user-attachments/assets/e39b8612-1537-4ab4-90be-b46b57bed3a5" />

