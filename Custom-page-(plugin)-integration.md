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

There are also other possible keys in `$admin_config` array but I have no idea how to use them.
```
  $admin_config[] = array(
    'preg_delimiter' => '#', // i have no idea
    'pages' => array(
      'page-name.php' => '^(?!.*page=[^=&]+).*$' // this is probably regex which should return true for your page to include this `admin_config` forms
    ),
    'forms' => array(
      'my_form' => array(
        'fields' => array(
          'my_field' => array()
        ),
      ),
    ),
  );
```