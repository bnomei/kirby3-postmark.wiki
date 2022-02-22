## Sending via SMTP
https://postmarkapp.com/developer/user-guide/send-email-with-smtp

```php
<?php

// regular "transactional" email
$to = 'roger.rabbit@disney.com';

$success = kirby()->email([
    'from' => new \Kirby\Cms\User([
        'email' => 'postmark@example.com', // your verified postmark sender
        'name' => 'Example Name', // your name
    ]),
    'to' => $to,
    'subject' => 'Sending E-Mails is fun',
    'body' => [
        'html' => '<h1>Headline</h1><p>Text</p>',
        'text' => "Headline\n\nText",
    ],
    'transport' => postmark()->transport(), // plugin helper to get SMTP config array
])->isSent();
```

## Sending via PHP lib (work in progress)
https://github.com/wildbit/postmark-php/wiki/Getting-Started#sending-your-first-email

```php
$client = postmark()->client();
$sendResult = $client->sendEmail("<sender signature>", 
    "ben@example.com", 
    "Hello from Postmark!",
    "This is just a friendly 'hello' from your friends at Postmark."
);

// Getting the MessageID from the response
echo $sendResult->MessageID;
```

> NOTE: I will add some more fluent helpers at some point later. Stay tuned.

## Sending Kirby Panel emails via Postmark

If you want to make Kirby use Postmark to send emails like the *password reset* from panel you have to set global `auth` and `email` config values. Thanks to @texnixe for your [support on this one](https://github.com/bnomei/kirby3-postmark/issues/2).

**site/config/config.php**
```php
return [
    // …other settings
    'auth' => [
        'methods' => ['password', 'password-reset'],
        'challenge' => [
            'email' => [
                'from'     => 'postmark@example.com', // your verified postmark sender
                'fromName' => 'Example Name',
            ]
        ]
    ],
    'email' => [
        'transport' => [
            'type' => 'smtp',
            'host' => 'smtp.postmarkapp.com',
            'port' => 587,
            'security' => true,
            'auth' => true,
            'username' => 'username',
            'password' => 'password',
        ]
    ]
];
```