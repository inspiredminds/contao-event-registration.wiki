# Template Variablen

**Folgende Template-Variablen stehen in den Event-Templates sowie dem Template für das _Event-Anmeldeformular_ zur Verfügung:**

- `$this->canRegister`: Ob für diese Veranstaltung eine Anmeldung möglich ist.
- `$this->registrationForm`: Enthält das Registrierungsformular.
- `$this->isFull`: Ob die maximale Anzahl an Anmeldungen für diese Veranstaltung erreicht wurde.
- `$this->isWaitingList`: Ob die maximale Anzahl an Anmeldungen für diese Veranstaltung erreicht wurde und ob die Warteliste aktiviert ist.
- `$this->registrationCount`: Der aktuelle Registrierungsstand für diese Veranstaltung.
- `$this->reg_min`: Die Mindestanzahl an Anmeldungen für diese Veranstaltung.
- `$this->reg_max`: Die maximale Anzahl an Anmeldungen für diese Veranstaltung.
- `$this->reg_regEnd`: Zeitstempel, nach dem eine Registrierung nicht mehr möglich ist.
- `$this->reg_cancelEnd`: Zeitstempel, nach dem eine Stornierung nicht mehr möglich ist.


## Beispiel

```html
<ul>
   	<li><b>Veranstaltungsort:</b> <?= $this->location ?><?php if ($this->address): ?> (<?= $this->address ?>)<?php endif; ?></li>
	<li><b>Anmeldungen:</b> <?= $this->registrationCount ?></li>
	<li>Dieser Kurs findet bei <b>min. <?= $this->reg_min ?> Anmeldung(en)</b> statt.</li>
	<li><b>Max. Teilnehmer:</b> <?= $this->reg_max ?></li>
	<li><b>Registrierungsende:</b> <?php echo date("d.m.Y H:i", $this->reg_regEnd); ?></li>
	<li><b>Stornierungsende:</b> <?php echo date("d.m.Y H:i", $this->reg_cancelEnd); ?></li>
  </ul>
```
### Frontendeausgabe:

<img width="906" height="135" alt="Screenshot 2025-08-24 152103" src="https://github.com/user-attachments/assets/d6b83420-1a9f-456b-b54f-d0ec621b3226" />


