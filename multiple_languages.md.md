# Multiple Languages

This extensions supports [`terminal42/contao-changelanguage`](https://github.com/terminal42/contao-changelanguage). If an event has a main event defined, then the aforementioned option will only be available in the main event. Any registrations will always be associated and counted towards the main event, thus the total number of registrations will be the same across all events associated with the main event.

This also applies to the template variables mentioned above. They will always reference the main event, if available.