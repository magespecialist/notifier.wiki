# For Developers: Basic

`msp/module-notifier` comes with a wide set of SPI and API for integration in 3rd party components or features extensions.

## Programmatically sending messages

It may happens you need a direct interface to the lowest level mechanism of **MSP Notifier to directly send a message
for your own custom code**.
In this case you may use `MSP\NotifierApi\Api\SendMessageInterface` interface by calling its method `execute`.
 
```
...
public function __construct(MSP\NotifierApi\Api\SendMessageInterface $sendMessage)
{
    $this->sendMessage = $sendMessage;
}
...
public function execute()
{
    ... // Your code
    try {
        $this->sendMessage->execute('my_channel_code', 'Hello world!');
    } catch (\Exception $e) {
        // Do error management here... maybe your channel does not exist?
    }
    ... // Your code
}
``` 

## Sending messages via API

A full set of REST API is available covering the main features.<br />
Please check `vendor/msp/module-notifier-api/etc/webapi.xml` file for a full list of web API.