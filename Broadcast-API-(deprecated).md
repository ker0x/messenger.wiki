# Broadcast API (deprecated)

_**Deprecated since version 3.2.0 and will be removed in version 4.0.0.**_

To create a broadcast message

```php
$response = $messenger->broadcast()->create('Hello World');
```

To send a broadcast message


```php
$messenger->broadcast()->send($response->getMessageCreativeId())
```
