Use `i18n_admin_config` hook and return array with your custom form data.

Example (form id `my_form` field id `my_field`):
```
add_filter('i18n_admin_config', 'any_name');
function any_name($admin_config) {
  $admin_config[] = array(
    'forms' => array(
      'my_form' => array(
        'fields' => array(
          'my_field' => array()
        ),
      ),
    ),
  );
  return $admin_config;
}
```