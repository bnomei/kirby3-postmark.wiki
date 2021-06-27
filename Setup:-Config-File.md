You can set the apitoken in the config.

**site/config/config.php**
```php
return [
    // other config settings ...
    'bnomei.postmark.apitoken' => 'YOUR-SERVER-TOKEN-HERE',
];
```

You can also set a callback if you use the [dotenv Plugin](https://github.com/bnomei/kirby3-dotenv).

**site/config/config.php**
```php
return [
    // other config settings ...
    'bnomei.postmark.apitoken' => function() { return env('POSTMARK_SERVER_TOKEN'); },
];
```

## Settings

| bnomei.postmark.              | Default        | Description               |            
|---------------------------|----------------|---------------------------|
| apitoken | `null callback` |  |