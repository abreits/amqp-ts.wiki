The amqp-ts API uses the following 3 classes:

##### [Connection class](Connection class)
- [constructor](Connection class#constructor)
- [close](Connection class#close)
- [declareExchange](Connection class#declareExchange)
- [declareQueue](Connection class#declareQueue)
- [declareTopology](Connection class#declareTopology)
- [completeConfiguration](Connection class#completeConfiguration)
- [deleteConfiguration](Connection class#deleteConfiguration)
- [initialized](Connection class#initialized)

##### [Message class](Message class)
- [constructor](Message class#constructor)
- [setContent](Message class#setContent)
- [getContent](Message class#getContent)
- [sendTo](Message class#sendTo)
- [ack](Message class#ack)
- [nack](Message class#nack)
- [reject](Message class#reject)
- [content](Message class#content)
- [fields](Message class#fields)
- [properties](Message class#properties)

##### [Exchange class](Exchange class)
- [constructor](Exchange class#constructor)
- [delete](Exchange class#delete)
- [close](Exchange class#close)
- [bind](Exchange class#bind)
- [unbind](Exchange class#unbind)
- [send](Exchange class#send)
- [rpc](Exchange class#rpc)
- [consumerQueueName](Exchange class#consumerQueueName)
- [activateConsumer](Exchange class#activateConsumer)
- [stopConsumer](Exchange class#stopConsumer)
- [initialized](Exchange class#initialized)
- [publish](Exchange class#publish) Deprecated, use [send](Exchange class#send) instead!
- [startConsumer](Exchange class#startConsumer) Deprecated, use [activateConsumer](Exchange class#activateConsumer) instead!

##### [Queue class](Queue class)
- [constructor](Queue class#constructor)
- [delete](Queue class#delete)
- [close](Queue class#close)
- [bind](Queue class#bind)
- [unbind](Queue class#unbind)
- [send](Queue class#send)
- [rpc](Queue class#rpc)
- [activateConsumer](Queue class#activateConsumer)
- [stopConsumer](Queue class#stopConsumer)
- [initialized](Queue class#initialized)
- [publish](Queue class#publish) Deprecated, use [send](Queue class#send) instead!
- [startConsumer](Queue class#startConsumer) Deprecated, use [activateConsumer](Queue class#activateConsumer) instead!

##### [log variable](Logging)
