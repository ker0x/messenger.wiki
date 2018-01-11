# Thread API

### Pass thrad control

```php
use Kerox\Messenger\Model\ThreadControl;

$passThreadControl = ThreadControl::create(1234567890, 1234567890);
$passThreadControl->setMetadata('additional content that the caller wants to set');

$messenger->thread()->pass($passThreadControl);
```

### Take thread control

```php
use Kerox\Messenger\Model\ThreadControl;

$takeThreadControl = ThreadControl::create(1234567890);
$takeThreadControl->setMetadata('additional content that the caller wants to set');

$messenger->thread()->take($takeThreadControl);
```