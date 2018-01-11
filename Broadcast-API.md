# Broadcast API

To create a broadcast message

```php
$response = $messenger->broadcast()->create('Hello World');
```

To send a broadcast message


```php
$messenger->broadcast()->send($response->getMessageCreativeId())
```
