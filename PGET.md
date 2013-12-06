PGET is a custom GET system used in TangoBB.

# Usage
```php
$PGET->g(string = 'parent');
```
In this URL: `http://website.com/index.php/parent/child`, will return `child`

This can also be used in multiple PGETs.
URL: `http://website.com/index.php/user/jt/display/signature`
* `$PGET->g('user')` returns `jt`
* `$PGET->g('display')` returns `signature`