# Event registration list

The _Event registration list_ module can be used to display a list of registrations for the current event on the event reader page. The list will show only confirmed registrations if the registration confirmation is enabled and it will also not show any cancelled registrations. By default the `mod_event_registration_list` template will use an automatically generated label for each entry according to the [`list.label`](https://docs.contao.org/dev/reference/dca/list/#labels) configuration of the `tl_event_registration` DCA. The default configuration uses the fields `firstname` and `lastname` - however, if your own form does not have these values, you will need to create a custom `mod_even_registration_list` template and output the correct field(s) accordingly. All of the submitted values of the registration form for each registration are available under the `form_data` key. For example:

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