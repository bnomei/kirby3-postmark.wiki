You can set the access and secret in the config. You need to generate them in the Postmark backend for the respective Stream.

**site/config/config.php**
```php
return [
    // other config settings ...
    'bnomei.postmark.access' => 'YOUR-SERVER-ACCESS-HERE',
    'bnomei.postmark.secret' => 'YOUR-SERVER-SECRET-HERE',
];
```

You can also set a callback if you use the [dotenv Plugin](https://github.com/bnomei/kirby3-dotenv).

**site/config/config.php**
```php
return [
    // other config settings ...
    'bnomei.postmark.access' => function() { return env('POSTMARK_ACCESS_TOKEN'); },
    'bnomei.postmark.secret' => function() { return env('POSTMARK_SECRET_TOKEN'); },
];
```

## Settings

| bnomei.postmark.              | Default        | Description               |            
|---------------------------|----------------|---------------------------|
| access | `null callback` |  |
| secret | `null callback` |  |