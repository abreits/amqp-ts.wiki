# Message class

The Message class defines an AMQP message.

## Contains

##### methods

- [constructor](#constructor)
- [setContent](#setContent)
- [getContent](#getContent)
- [sendTo](#sendTo)
- [ack](#ack)
- [nack](#nack)
- [reject](#reject)

##### properties

- [content](#content)
- [fields](#fields)
- [properties](#properties)

## Detailed reference

A detailed reference explaining the meaning and use of each method and property.

### constructor <a name="constructor"></a>
```TypeScript
constructor ( content?: any,
              options?: any)
```
> Creates a new message.
>
> ##### parameters
> -   `content?: any` : message content.
> -   `options?: any` : message options, as defined in [amqplib](http://www.squaremobius.net/amqp.node/channel_api.html#channel_publish), defaults to `{}`.
>
> ##### example
>
> ```TypeScript
> import * as Ampq from "amqp-ts";
> msg1 = new Amqp.Message("TestMessage");
> msg2 = new Amqp.Message({name: "TemporaryTest", value: 12345}, {expiration: 100000});
> ```

### message.setContent <a name="setContent"></a>
```TypeScript
setContent ( content: any );
```
> Replaces the message content with the given content. It transforms the given content to a `Buffer`:
>   - *Buffer* : send the content as is (no preprocessing).
>   - *string* : create a Buffer from the string and send that buffer.
>   - *everything else* : create a Buffer from the to JSON converted object and, if not defined, set the contentType option to `"application/json"`.
>
> ##### parameters
> -   `content?: any` : new message content.
>
> ##### example
>
> ```TypeScript
> message.setContent("TestMessage");
> ```

### message.getContent <a name="getContent"></a>
```TypeScript
message.getContent (): any
```
> Returns the content from the content property and converts it to a javascript structure if the contentType property is set to `application/json`, otherwise it converts the content to a string.
>
> ##### result
> -   `any` : converted content buffer.
>
> ##### example
>
> ```TypeScript
> var msgContent = message.getContent();
> ```

### message.sendTo <a name="sendTo"></a>
```TypeScript
message.sendTo ( destination: Exchange | Queue,
                  routingKey?: string)
```
> Send the message to an exchange or queue.
>
> ##### example
>
> ```TypeScript
> message.sendTo(exchange);
> ```

### message.ack <a name="ack"></a>
```TypeScript
message.ack (allUpTo?: boolean)
```
> Acknowledges a message. Only works inside consumer function of [queue.activateConsumer](Queue class#activateConsumer) or [exchange.ActivateConsumer](Exchange class#activateConsumer).
>
> ##### parameters
> -   `allUpTo?: boolean` : acknowledge all messages upto this one, defaults to `false`.
>
> ##### example
>
> ```TypeScript
> queue.activateConsumer((msg) => {
>     //process the msg
>     msg.ack();
> });

### message.nack <a name="nack"></a>
```TypeScript
message.nack (allUpTo?: boolean, requeue?: boolean)
```
> Does explicitly not acknowledge the message. Only works inside consumer function of [queue.activateConsumer](Queue class#activateConsumer) or [exchange.ActivateConsumer](Exchange class#activateConsumer).
>
> ##### parameters
> -   `allUpTo?: boolean` : nacks all messages upto this one, defaults to `false`.
> -   `requeue?: boolean` : requeue the nacked message, defaults to `true`.
>
> ##### example
>
> ```TypeScript
> queue.activateConsumer((msg) => {
>     //process the msg
>     if(we_cannot_process_this_message) {
>         msg.nack();
>     } else {
>         msg.ack();
>     }
> });

### message.reject <a name="reject"></a>
```TypeScript
message.reject (requeue?: boolean)
```
> Does reject the message. Only works inside consumer function of [queue.activateConsumer](Queue class#activateConsumer) or [exchange.ActivateConsumer](Exchange class#activateConsumer).
>
> ##### parameters
> -   `requeue?: boolean` : requeue the rejected message, defaults to `true`.
>
> ##### example
>
> ```TypeScript
> queue.activateConsumer((msg) => {
>     //process the msg
>     if(we_cannot_process_this_message) {
>         msg.reject();
>     } else {
>         msg.ack();
>     }
> });

### message.content <a name="content"></a>
```TypeScript
message.content: Buffer
```
> Buffer that contains the content of the message that is sent or received.

### message.fields <a name="fields"></a>
```TypeScript
message.fields: any
```
> Structure that contains the fields of the message that is received.

### message.properties <a name="properties"></a>
```TypeScript
message.properties: any
```
> Structure that contains the properties of the message that is received or the options of the message that will be sent.
