### Insights API

To get daily unique active thread counts

```php
$user = $messenger->insights()->threads();
```

To get daily unique conversation counts broken down by user feedback actions

```php
$user = $messenger->insights()->feedback();
```
