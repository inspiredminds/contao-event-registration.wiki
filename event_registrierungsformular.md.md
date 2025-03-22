# Event Registrierungsformular

Erstellen sie im Contao Formulargenerator ein Registrierungsformular nach ihren Wünschen oder wählen sie aus dem Formulargenerator ein Formular aus, dass für die Registrierung verwendet werden soll.

Je nachdem ob sie einzelne Events registrierbar oder Mehrfachregistrierungen anbieten möchten, unterscheiden sich die Formulare in den Feldern.

### Registrierungsformular für einzelne Registrierungen

![Registrierungsformular für einzelne Registrierungen](https://github.com/user-attachments/assets/bbce7b7f-debf-4ee3-a93e-7b79af32ae8f)

### Optionales Feld für eine benutzerdefinierte Teilnehmerzahl

Standardmäßig wird für jede Anmeldung eine Person angenommen. Es ist jedoch auch möglich, dem Teilnehmer, der sich für eine Veranstaltung anmeldet, die Anzahl der Personen für diese Anmeldung selbst zu überlassen. Fügen sie dazu ein neues Textfeld (vorzugsweise mit numerischer Validierung) mit dem Feldnamen `amount` in das Formular ein. Dadurch wird die Standardanzahl überschrieben und die Gesamtzahl der Anmeldungen erhöht sich ebenfalls um diesen Betrag.

> [!NOTE]
> Benutzerdefinierte Teilnehmerzahlen sind ausschließlich in Registrierungsformularen für einzelne Event Registrierungen nutzbar, da hier der Bezug zu dem Event klar gegeben ist.

![Feld für benutzerdefinierte Teilnehmerzahl](https://github.com/user-attachments/assets/a555bae7-1308-48aa-a17e-2938a89233ef)

***

### Registrierungsformular für Mehrfachregistrierung

Damit ausgewählte Events im Registrierungsformular angezeigt werden, fügen sie dem Formular ein weiteres Feld vom Typ `Ausgewählte Events` hinzu.

![grafik](https://github.com/user-attachments/assets/62e57183-4c74-4f99-a8c6-69c2feb4c23c)

![grafik](https://github.com/user-attachments/assets/b759829f-54be-4d98-a9b2-84de3e630d4c)

![grafik](https://github.com/user-attachments/assets/aa04bc8c-5e7d-4611-8e2b-c03915ba86fe)