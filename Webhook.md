### Webhook API

To be able to send messages to an user, you need to configure a webhook in your Facebook application. To do that, follow the instructions [here](https://developers.facebook.com/docs/messenger-platform/guides/setup). 

Once your webhook is configured, you need to validate the callback URL

```php
if (!$messenger->webhook()->isValidToken()) {
    // Display an error
}

$challenge = $messenger->webhook()->challenge();

header("HTTP/1.1 200 OK");
echo $challenge;
```

Then you will be able to handle callbacks from messenger
 
```php
if (!$messenger->webhook()->isValidCallback()) {
    header("HTTP/1.1 400 Invalid Request");
}

$events = $messenger->webhook()->getCallbackEvents();
foreach ($events as $event) {
    if ($event instance of MessageEvent) {
        $message = $event->getMessage();
        
        echo $message->getMessageId();
        echo $message->getSequence();
        
        if ($message->hasText()) {
            echo $message->getText();
        }
        
        if ($message->hasQuickReply()) {
            echo $message->getQuickReply();
        }
        
        if ($message->hasAttachments()) {
            print_r($message->getAttachments());
        }
    }
    
    if ($event instance PostbackEvent) {
        $postback = $event->getPostback();
        
        echo $postback->getPayload();
    }
}

header("HTTP/1.1 200 OK")
``` 