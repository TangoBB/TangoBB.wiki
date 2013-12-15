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