**Available in TangoBB 1.3.0-A2 and newer.**

# Displaying the Captcha.
```php
$TANGO->captcha->display()
```
It will return the captcha image including the input fields.

#Verifying the Captcha
```php
$TANGO->captcha->verify()
```
It will return a `TRUE` if the captcha is correct.
<br />
It will return an `exception` with an error message if the captcha is wrong.
