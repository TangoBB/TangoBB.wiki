### Creating a new page.
To create a new page on the administration panel, the required codes are as shown below.
```php
<?php

  define('BASEPATH', 'Staff');
  require_once('../applications/wrapper.php');

  if( !$TANGO->perm->check('access_administration') ) { header('Location: ' . SITE_URL); }
  require_once('template/top.php');

  //Page contents here.

  require_once('template/bot.php');

?>
```
### Content boxes.
The code below will generate a content box for the admin panel.
```php
$ADMIN->box($header, $content, $table = "", $column = "6")
```
`$column` will be an integer from 1-12. Defaults to 6 if unspecified.