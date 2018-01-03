Como primer paso hay que instanciar la clase `Resty\Logger\Logger` y asignarle el/los handle/s que se encargarán de almacernar los logs:

__Ejemplo__

```php
use Resty\Logger\LogLevel;
use Resty\Logger\Handler\File;
use Resty\Logger\Logger;

$fileHandler = (new File())
    ->config([
        'logLevel' => LogLevel::DEBUG,
        'output' => '/tmp',
        'channel' => 'default'
    ]);

$logger = (new Logger())
    ->append($fileHandler);
```

Una vez realizado esto, ya podemos disponer del log e ir guardando la información que deseemos. Para ello disponemos de una serie de métodos para cada uno de los niveles de logs.

| Método | Nivel | Variable |
|---|---|---|
| emergency | EMERGENCY | \Resty\Logger\LogLevel::EMERGENCY |
| alert | ALERT | \Resty\Logger\LogLevel::ALERT |
| critical | CRITICAL | \Resty\Logger\LogLevel::CRITICAL |
| warning | WARNING | \Resty\Logger\LogLevel::WARNING |
| notice | NOTICE | \Resty\Logger\LogLevel::NOTICE |
| info | INFO | \Resty\Logger\LogLevel::INFO |
| debug | Debug | \Resty\Logger\LogLevel::DEBUG |

__Ejemplos__

```php
$logger->alert("Este es un mensaje");
$logger->debug("Este es otro mensaje!", ["context" => "my context"]);
```