### Insights API

To get daily unique active thread counts

```php
$threads = $messenger->insights()->threads();
```

To get daily unique conversation counts broken down by user feedback actions

```php
$feedback = $messenger->insights()->feedback();
```
