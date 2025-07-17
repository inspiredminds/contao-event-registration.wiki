# Frontend Module

**Die Erweiterung bietet 6 neue Event-Module:**

- **Event-Registrierungsformular**
- **Event-Registrierungsbestätigung**
- **Event-Registrierungsstornierung**
- **Event-Registrierungsliste**
- **Event-Registrierungskalender**
- **Event-Registrierungen**

**Alle diese Module sind optional.** 

### Veranstaltungsregistrierungsformular

> [!IMPORTANT]
> Das Modul _Event-Registrierungsformular_ muss auf derselben Seite wie das _Veranstaltungslesermodul_ eingefügt werden und zeigt das _Veranstaltungsregistrierungsformular_ an, sofern die Registrierung für die Veranstaltung aktiviert ist. Alternativ ist dieses Formular auch als Vorlagenvariable in Veranstaltungsvorlagen verfügbar.


## Bestätigung und Stornierung der Event-Registrierung:

Die _Bestätigungs- und Stornierungsformulare_ können auf anderen Seiten eingefügt werden. In diesem Fall müssen Sie diese Seiten ebenfalls in den Kalendereinstellungen angeben. Andernfalls wird vorausgesetzt, dass diese Module auch auf der Veranstaltungsanzeigeseite vorhanden sind. Die Module ermöglichen die Definition eines Knotens für detaillierte Inhalte. Dieser Inhalt wird angezeigt, wenn eine Veranstaltungsanmeldung erfolgreich bestätigt oder storniert wurde. Sie können außerdem eine Benachrichtigung auswählen, die nach erfolgreicher Stornierung bzw. Bestätigung versendet wird. Wenn Sie weder die Bestätigungs- noch die Stornierungsfunktion benötigen, müssen diese Module nicht erstellt werden.


## Event-Registrierungsliste

Mit dem Modul _Event-Registrierungsliste_ können Sie eine Liste der Anmeldungen für die aktuelle Veranstaltung auf der Veranstaltungsseite anzeigen. Die Liste zeigt nur bestätigte Anmeldungen an, sofern die Anmeldebestätigung aktiviert ist. Abgesagte Anmeldungen werden nicht angezeigt. Standardmäßig `mod_event_registration_list` verwendet die Vorlage für jeden Eintrag ein automatisch generiertes Label entsprechend der DCA- `list.label` Konfiguration `tl_event_registration`. Die Standardkonfiguration verwendet die Felder `firstname` und `lastname`. Sollte Ihr eigenes Formular diese Werte jedoch nicht enthalten, müssen Sie eine benutzerdefinierte `mod_even_registration_list` Vorlage erstellen und die korrekten Felder entsprechend ausgeben. Alle übermittelten Werte des Registrierungsformulars für jede Anmeldung sind unter dem `form_data` Schlüssel verfügbar.

**Beispiel:**

```php
<?php $this->extend('block_unsearchable'); ?>

<?php $this->block('content'); ?>
  <ul>
    <?php foreach ($this->registrations as $registration): ?>
      <li><?= $registration->form_data->my_form_field ?></li>
    <?php endforeach; ?>
  </ul>
<?php $this->endblock(); ?>
```