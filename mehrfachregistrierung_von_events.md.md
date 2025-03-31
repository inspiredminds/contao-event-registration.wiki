# Mehrfachregistrierung von Events

Die Erweiterung bietet die Möglichkeit, mehrere Events im Event-Registrierungskalender per Checkbox auszuwählen und dem Registrierungsformular zuzufügen.

## Event-Registrierungskalender anlegen

![grafik](https://github.com/user-attachments/assets/72aa59da-7305-4ea0-84d2-c4e2b31867b4)

![grafik](https://github.com/user-attachments/assets/fc4a68d0-1a25-4d7e-905d-79252ecd8629)

![grafik](https://github.com/user-attachments/assets/6a5d48a6-700c-497a-ba75-b405c8cdb601)

![grafik](https://github.com/user-attachments/assets/9c4cb0dc-5b94-406f-8817-12a277882f29)

## Event-Registrierungsformular anlegen

Erstellen sie im Contao Formulargenerator ein Registrierungsformular nach ihren Wünschen oder wählen sie aus dem Formulargenerator ein Formular aus, dass für die Registrierung verwendet werden soll.

Je nachdem ob sie einzelne Events registrierbar machen oder Mehrfachregistrierungen anbieten, unterscheiden sich die Formulare in den Formularfeldern.

## Unterschiede der Formulare

**Registrierungsformular für einzelne Event-Registrierungen:** Wählt ein Teilnehmer ein Event aus dem Event-Kalender aus UND dieses Event ist registrierbar (buchbar), wird das Registrierungsformular angezeigt. Bei nicht registrierbaren Events bleibt das Registriergsformular verborgen.
Bei einer Registrierung wird von einem Teilnehmer ausgegangen. Der Teilnehmer kann aber die Teilnehmeranzahl überschreiben, wenn ein Feld mit dem Feldnamen `amount` in dem Formular vorhanden ist.

**Registrierungsformular für Mehrfachregistrierung:** Der Teilnehmer kann im Event-Kalender mehrere Events per Checkbox markieren und dem Registrierungsformular hinzufügen. Umgekehrt wird durch Abwahl einer Checkbox im Event-Kalender ein Event aus dem Formular wieder entfernt.

***

### Registrierungsformular für einzelne Event-Registrierungen

![Registrierungsformular für einzelne Registrierungen](https://github.com/user-attachments/assets/bbce7b7f-debf-4ee3-a93e-7b79af32ae8f)

### Feld für eine benutzerdefinierte Teilnehmerzahl (optional)

Standardmäßig wird für jede Anmeldung eine Person angenommen. Es ist jedoch auch möglich, dem Teilnehmer, der sich für eine Veranstaltung anmeldet, die Anzahl der Personen für diese Anmeldung selbst zu überlassen. Fügen sie dazu ein neues Textfeld (vorzugsweise mit numerischer Validierung) mit dem Feldnamen `amount` in das Formular ein. Dadurch wird die Standardanzahl überschrieben und die Gesamtzahl der Anmeldungen erhöht sich ebenfalls um diesen Betrag.

> [!NOTE]
> Die Möglichkeit durch den Teilnehmer eine _benutzerdefinierte Teilnehmerzahl_ anzugeben, ist ausschließlich in Registrierungsformularen für einzelne Event-Registrierungen nutzbar, da hier der Bezug zu dem Event klar gegeben ist.

![Feld für benutzerdefinierte Teilnehmerzahl](https://github.com/user-attachments/assets/0999e973-aa31-478d-a8a4-b1476d3a99d2)

![Feld für benutzerdefinierte Teilnehmerzahl](https://github.com/user-attachments/assets/a555bae7-1308-48aa-a17e-2938a89233ef)

***

### Registrierungsformular für Mehrfachregistrierung

Für die Mehrfachregistrierung von Events benötigen sie in ihrem Registrierungsformular ein Feld vom Feldtyp `Ausgewählte Events`. Die im Event-Kalender per Checkbox ausgewählten Events, werden dann an dieser Stelle des Registrierungsformulars mit Datum und Uhrzeit aufgelistet.

![grafik](https://github.com/user-attachments/assets/62e57183-4c74-4f99-a8c6-69c2feb4c23c)

![grafik](https://github.com/user-attachments/assets/b759829f-54be-4d98-a9b2-84de3e630d4c)

![grafik](https://github.com/user-attachments/assets/aa04bc8c-5e7d-4611-8e2b-c03915ba86fe)

![grafik](https://github.com/user-attachments/assets/d6fd9382-3720-4ff8-b031-db8dcbb243ae)

