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