Los handlers permiten guardar un mensaje de log en un repositorio particular.
Por el momento solo existen 2:

| Clase | Descripción |
|---|---|
| \Resty\Logger\Handler\File | Escribe el log en un archivo físico |
| \Resty\Logger\Handler\Dummy | Fake para ambientes de tests |

## File

### Formato de salida

El formarto por defecto es el siguiente:

```
[<date>] <level> <uid> [@<channel>] - <message> - <context>
```

Ejemplo:

```shell
[2018-01-02T20:53:51+00:00] alert 7177fb4c1d3506cf67d5dd5aab34d969 @default - Este es un mensaje - []
```

| Segmento | Descripción |
|---|---|
| date | Formato en estándar [ISO 8601](http://www.iso.org/iso/home/store/catalogue_tc/catalogue_detail.htm?csnumber=40874) |
| level | Nombre del nivel del log según [PSR-3](http://www.php-fig.org/psr/psr-3/#psrlogloglevel) |
| uid | Identificador único para todos los mensajes de una transacción |
| channel | Opcional. Agrupador |
| message | Mensaje |
| context | Contexto del mensaje |

### Api

**setChannel** 
```php
setChannel(string $channel):self
```

Asigna nombre del agrupador

**setLogLevel**
```php
setLogLevel(string $level):self
```

Setea el nivel de log máximo que guardara descargando los logs de nivel superior

**setOutput**
```php
setOutput(string $output):self
```

Define en directorio/archivo en donde se almacenaran los logs. Si recibe un archivo válido se almacenaran en el mismo. Si en cambio recibe un directorio válido, se creara un archivo dentro de él con el formato `log_YYYYMMDD.log`

**config**
```php
config(array $config):self
```

Permite setear toda la configuración mediante un array

**Ejemplos**

```php
$fileHandler = (new File())
    ->config([
        'logLevel' => LogLevel::ALERT,
        'output' => '/tmp',
        'channel' => 'default'
    ]);
```

```php
$fileHandler = new File();
$fileHandler->setLogLevel(LogLevel::ALERT)
    ->setOutput('/tmp')
    ->setChannel('default');
```

## Dummy

Este handler esta pensado para poder ser utilizado en ambientes de test, testing unitario, integracion, etc.

**Ejemplos**

```php
$dummyHandler = new Dummy();
```

```php
# Todos los metodos invocados no ejecutarán ninguna acción
$dummyHandler = (new Dummy())
    ->config([
        'logLevel' => LogLevel::ALERT,
        'output' => '/tmp',
        'channel' => 'default'
    ]);
```