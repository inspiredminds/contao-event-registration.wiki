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
