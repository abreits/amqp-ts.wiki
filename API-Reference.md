## [Connection class](Connection class)

The connection class defines the connection with the AMQP server.

### methods

- [constructor](Connection class#constructor)
- [close](Connection class#close)
- [declareExchange](Connection class#declareExchange)
- [declareQueue](Connection class#declareQueue)
- [completeConfiguration](Connection class#completeConfiguration)
- [deleteConfiguration](Connection class#deleteConfiguration)

### properties

- [initialized](Connection class#initialized)


## [Exchange class](Exchange class)

The Exchange class defines an AMQP exchange. Normally only created from within a connection with `declareExchange()`.

### methods

- [constructor](Exchange class#constructor)
- [delete](Exchange class#delete)
- [close](Exchange class#close)
- [bind](Exchange class#bind)
- [unbind](Exchange class#unbind)
- [publish](Exchange class#publish)
- [rpc](Exchange class#rpc)
- [consumerQueueName](Exchange class#consumerQueueName)
- [startConsumer](Exchange class#startConsumer)
- [stopConsumer](Exchange class#stopConsumer)

### properties

- [initialized](Exchange class#initialized)


## [Queue class](Queue class)

The Queue class defines an AMQP queue. Normally only created from within a connection with `declareQueue()`.

### methods

- [constructor](Queue class#constructor)
- [delete](Queue class#delete)
- [close](Queue class#close)
- [bind](Queue class#bind)
- [unbind](Queue class#unbind)
- [publish](Queue class#publish)
- [rpc](Queue class#rpc)
- [startConsumer](Queue class#startConsumer)
- [stopConsumer](Queue class#stopConsumer)

### properties

- [initialized](Queue class#initialized)