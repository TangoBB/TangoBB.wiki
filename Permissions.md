Permissions are used to prevent or allow features to be access by any usergroup throughout the forum. Including the ACP.

# Usage
### Check
Checks if the user has a certain permission in their usergroup.
```php
$TANGO->perm->check('permission_name' = string)
```
Returns `true` if user has permission and `false` if user does not have the permission.
### Creating Permission
```php
$TANGO->perm->create('permission_name' = string)
```
It will return `false` if there is any error, and `true` if permission is created successfully.