# Notifications and Simple Tokens

The [terminal42/contao-notification_center extension](https://github.com/terminal42/contao-notification_center) is required to send notifications.

## Simple Tokens

Within notifications, _as well as the node content of the confirmation and cancellation modules_, the following simple tokens are available:

- `##event_*##`: All variables of the event.
- `##reg_*##`: All variables of the registration (this includes all form data).
- `##reg_amount##`: The amount of people for one registration.
- `##reg_count##`: The respective registration count.
- `##reg_confirm_url##`: The URL with which the registration can be confirmed.
- `##reg_cancel_url##`: The URL with which the registration can be cancelled.