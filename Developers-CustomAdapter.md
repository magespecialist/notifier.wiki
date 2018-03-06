# For Developers: Writing a custom adapter

MSP Notifier comes with a set of ready adapter provided by `msp/module-notifier-core-adapters`, but if you need to write your own
adapter, you can do it and inject it via DI in the main engine.

Check `msp/module-notifier-core-adapters` and `msp/module-notifier-admin-push-adapter` for implementation examples.

## How to write it

When writing a new adapter you will need to define all the following entities:

- Adapter Engine
- Form Modifier for custom parameters
- Message Validator
- Parameters Validator

## Adapter engine

An adapter engine is a simple class implementing `MSP\Notifier\Model\AdapterEngine\AdapterEngineInterface`.<br />
This class is responsible for taking a message and delivering it to its destination.

It usually has a single `execute` public method with the following prototype:

`public function execute(string $message, array $params = []): bool`

Check [Telegram Adapter](//github.com/magespecialist/notifier-core-adapters/blob/master/Model/AdapterEngine/Telegram.php) for a working example.

This method **MUST** do three fundamental tasks:

- Deliver the message in `$message` with configuration parameters from `$params`
- Return `true` in case of success
- **Throw an exception** in case of failure

**Please note:** that this method should never return `false`. In case of failure **it MUST throw an exception**.

### Parameters

The array parameter in `$params` comes from your channel's configuration specific parameters.

If we take the Telegram adapter as example we can see it requires, other than the message itself, a `token` and a `chat_id`.
We will find these parameters directly inside `$params` as hash:

```
array(
    'token' => 'my_configured_token',
    'chat_id' => 'my_configured_chat_id'
)
```

Check [Channels section](./Fundamentals#channels) for further information on channels configuration.

## Adapter Repository injection

`AdapterEngineInterface` classes should never be called directly (unless you know exactly what you are doing), but
they are handled by `MSP\Notifier\Model\AdapterRepository` and therefore injected in it via `di.xml`.

Once you created your `AdapterEngineInterface` class, you must inject via di in the global area:

```
...
<type name="MSP\Notifier\Model\AdapterRepository">
    <arguments>
        <argument name="adapters" xsi:type="array">
            <item name="my_custom_adapter" xsi:type="object">My\NameSpace\Model\Adapter\MyAdapter</item>
        </argument>
    </arguments>
</type>
...
```

This will register a new adapter with code `my_custom_adapter` that will be automatically available in your adapters list.

Check [here](//github.com/magespecialist/notifier-core-adapters/blob/master/etc/di.xml) for a working example.

## Form Modifier for custom parameters

Every adapter may need additional parameter to be configured, for example an `email` adapter will require a recipient email as
well as a `telegram` adapter will require a `token` and a `chat_id` to deliver its message.

In order to make each adapter independent and 100% flexible, we provided a `DataProvider` modifier mechanism.

Example:

```
...
<virtualType name="MSP\Notifier\Ui\DataProvider\Form\Channel\Modifier\Pool">
    <arguments>
        <argument name="modifiers" xsi:type="array">
            <item name="my_custom_adapter" xsi:type="array">
                <item name="class"
                      xsi:type="string">My\NameSpace\Ui\DataProvider\Form\Channel\Modifier\MyAdapter</item>
                <item name="sortOrder" xsi:type="number">1000</item>
            </item>
        </argument>
    </arguments>
</virtualType>
...
```

Your custom DataProvider class must:

- Implement `MSP\Notifier\Model\Channel\ModifierInterface`
- Define a method `getAdapterCode` returning the code of the adapter you are referring
- Define a `modifyMeta` and `modifyData` as required by Magento Modifiers.

Your parameters specific list and configuration will be provided as UI Form component structure, from `modifyMeta` method.

Check [here](//github.com/magespecialist/notifier-core-adapters/blob/master/Ui/DataProvider/Form/Channel/Modifier/Telegram.php) to have a working example.
 


 
