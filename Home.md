## Start

First, you have to create a Messenger instance

```php
use Kerox\Messenger\Messenger;

$messenger = new Messenger($appSecret, $verifyToken, $pageToken);
```

## API version

If necessary, you can specify which version of the API to use by passing the version number as a string in the fourth parameter

```php
use Kerox\Messenger\Messenger;

$messenger = new Messenger($appSecret, $verifyToken, $pageToken, 'v3.0');
```

By default, version `v5.0` is used
