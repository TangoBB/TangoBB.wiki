The BBCode parser used in TangoBB is a very simple library.

Access: `$TANGO->lib_parse`

# Custom BBCodes
`$TANGO->lib_parse->addCode($find, $replace)`

Example:
```php
$TANGO->lib_parse->addCode(
  '/\[b\](.*?)\[\/b\]/is',
  '<strong>$1</strong>'
)
```
This will create a "[b][/b]" or bold code. The usage is similar to PHP `preg_replace()` function.