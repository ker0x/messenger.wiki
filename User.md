### User API

To retrieve user's informations

```php
$user = $messenger->user()->profile(<sender_id>);

$user->getFirstname();
$user->getLastname();
$user->getProfilePic();
$user->getLocale();
$user->getTimezone();
$user->getGender();
$user->getIsPaymentEnabled();
```
