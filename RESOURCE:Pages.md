You can create a page with the example below.
```php
<?php
 
  define('BASEPATH', 'Forum');
  require_once('applications/wrapper.php');

  $TANGO->tpl->getTpl('page');

  $TANGO->tpl->addParam(
      array(
          'page_title',
          'content'
      ),
      array(
          'Page Title',
          'Page Contents.'
      )
  );

  echo $TANGO->tpl->output();

?>
```