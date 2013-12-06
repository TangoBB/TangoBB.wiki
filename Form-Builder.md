The form builder is optional in creating forms on TangoBB.
# Usage
```php
$FORM->build(
  $type,
  $label,
  $name,
  $addiitonal = array()
)
```
Available $type
* **Text Fields** - text, password, email, hidden.
* **Select Fields** - radio, checkbox
* **Buttons** - submit