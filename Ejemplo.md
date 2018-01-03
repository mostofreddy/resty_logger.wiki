```php
use Resty\Logger\LogLevel;
use Resty\Logger\Handler\File;
use Resty\Logger\Handler\Dummy;
use Resty\Logger\Logger;

$fileHandler = (new File())
    ->config([
        'logLevel' => LogLevel::ALERT,
        'output' => '/tmp',
        'channel' => 'default'
    ]);

$fileHandler2 = (new File())
    ->config([
        'logLevel' => LogLevel::DEBUG,
        'output' => '/tmp',
        'channel' => 'db'
    ]);

$dummyHandler = new Dummy();

$logger = (new Logger())
    ->append($fileHandler)
    ->append($fileHandler2)
    ->append($dummyHandler);

$logger->alert("Este es un mensaje", []);
$logger->debug("Este es otro mensaje!", []);
```

```shell
// archivo: /tmp/log_20180102.log

[2018-01-02T20:53:51+00:00] alert 7177fb4c1d3506cf67d5dd5aab34d969 @default - Este es un mensaje - []
[2018-01-02T20:53:51+00:00] alert 7177fb4c1d3506cf67d5dd5aab34d969 @db - Este es un mensaje - []
[2018-01-02T20:53:51+00:00] debug 7177fb4c1d3506cf67d5dd5aab34d969 @db - Este es otro mensaje! - []

```