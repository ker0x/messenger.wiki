# Profile API

This API allow you to configure your messenger's bot

### Adding properties

```php
$persistentMenus = [
    (new PersistentMenu())->setComposerInputDisabled(true)->addButtons([
        (new Nested('My Account', [
            new Postback('Pay Bill', 'PAYBILL_PAYLOAD'),
            new Postback('History', 'HISTORY_PAYLOAD'),
            new Postback('Contact Info', 'CONTACT_INFO_PAYLOAD'),
        ])),
        (new WebUrl('Latest News', 'http://petershats.parseapp.com/hat-news'))->setWebviewHeightRatio('full')]),
    (new PersistentMenu('zh_CN'))
];

$greetings = [
    new Greeting('Hello!'),
    new Greeting('Timeless apparel for the masses.', 'en_US'),
]);

$paymentSettings = (new PaymentSettings())->setPrivacyUrl('http://www.facebook.com')
    ->setPublicKey('YOUR_PUBLIC_KEY')
    ->addTestUser(12345678);

$targetAudience = (new TargetAudience('custom', ['US'], ['FR']))
    ->addWhitelistCountry('CA')
    ->addBlacklistCountry('IT');

$profileSettings = (new ProfileSettings())
    ->addPersistentMenus($persistentMenus)
    ->addStartButton('GET_STARTED_PAYLOAD')
    ->addGreetings($greetings)
    ->addWhitelistedDomains(['https://petersfancyapparel.com'])
    ->addAccountLinkingUrl('https://www.example.com/oauth?response_type=code&client_id=1234567890&scope=basic')
    ->addPaymentSettings($paymentSettings)
    ->addTargetAudience($targetAudience);

$messenger->profile()->add($profileSettings);
```

### Getting properties

```php
$messenger->profile()->get(['persistent_menu', 'greeting', 'get_started']);
```

### Deleting properties

```php
$messenger->profile()->delete(['persistent_menu', 'greeting', 'get_started']);
```