# Template Variables

The following template variables are available in event templates as well as the template for the event registration form:

- `$this->canRegister`: Whether registration is possible for this event.
- `$this->registrationForm`: Contains the registration form.
- `$this->isFull`: Whether the maximum amount of registrations have been reached for this event.
- `$this->isWaitingList`: Whether the maximum amount of registrations have been reached for this event and waiting list is enabled.
- `$this->registrationCount`: The current registration count for this event.
- `$this->reg_min`: The minimum amount of registrations for this event.
- `$this->reg_max`: The maximum amount of registrations for this event.
- `$this->reg_regEnd`: Timestamp after which registration is not possible anymore.
- `$this->reg_cancelEnd`: Timestamp after which cancellation is not possible anymore.

## Example

```html
<ul>
   	<li><b>Location:</b> <?= $this->location ?><?php if ($this->address): ?> (<?= $this->address ?>)<?php endif; ?></li>
	<li><b>Registrations:</b> <?= $this->registrationCount ?></li>
        <li>This course will take place with a <b>minimum of <?= $this->reg_min ?></b></li>
	<li><b>Max. participants:</b> <?= $this->reg_max ?></li>
	<li><b>End of registration:</b> <?php echo date("m-d-Y H:i a", $this->reg_regEnd); ?></li>
	<li><b>End of cancellation:</b> <?php echo date("m-d-Y H:i a", $this->reg_cancelEnd); ?></li>
  </ul>
```
### Frontend Output

<img width="703" height="121" alt="Output Frontend" src="https://github.com/user-attachments/assets/c973c9f4-1c90-4dc0-93d5-5125a15dd717" />


