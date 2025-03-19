[![](https://img.shields.io/packagist/v/inspiredminds/contao-event-registration.svg)](https://packagist.org/packages/inspiredminds/contao-event-registration)
[![](https://img.shields.io/packagist/dt/inspiredminds/contao-event-registration.svg)](https://packagist.org/packages/inspiredminds/contao-event-registration)

# Documentation

![EN](img/en.png)[English manual](en.md)

![DE](img/de.png)[Deutsches Handbuch](de.md)

## About

This extension enables registrations for events. These events can have an optional maximum and minimum number of registrations. A registration period can also be defined. Optionally, registrations can also be required for confirmation. All registrations are summarized in the main event if the ChangeLanguage extension is used.

Starting with version 2.2.0 you can also allow visitors to register for multiple events at once. For this there are now two new features:

- An Event registration calendar front end module which renders a normal calendar module (just like the regular calendar) with a checkbox for each event in the calendar.
- A Selected event form field, which will display and later process the selection in a form of the form generator.


## Installation

**Via Composer:** `composer require inspiredminds/contao-event-registration` (or: `php composer.phar require inspiredminds/contao-event-registration`

**Via Contao-Manager:** In the Contao Manager, search for `Event Registration`



