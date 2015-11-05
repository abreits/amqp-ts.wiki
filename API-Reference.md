## [Connection class](API Reference - Connection)

The connection class defines the connection with the AMQP server.

### methods

- [constructor](API Reference - Connection#constructor)
- [close](API Reference - Connection#close)
- [declareExchange](API Reference - Connection#declareExchange)
- [declareQueue](API Reference - Connection#declareQueue)
- [completeConfiguration](API Reference - Connection#completeConfiguration)
- [deleteConfiguration](API Reference - Connection#deleteConfiguration)

### properties

- [initialized](API Reference - Connection#initialized)


## [Exchange class](API Reference - Exchange)

The Exchange class defines an AMQP exchange. Normally only created from within a connection with `declareExchange()`.

### methods

- [constructor](API Reference - Exchange#constructor)
- [delete](API Reference - Exchange#delete)
- [close](API Reference - Exchange#close)
- [bind](API Reference - Exchange#bind)
- [unbind](API Reference - Exchange#unbind)
- [publish](API Reference - Exchange#publish)
- [rpc](API Reference - Exchange#rpc)
- [consumerQueueName](API Reference - Exchange#consumerQueueName)
- [startConsumer](API Reference - Exchange#startConsumer)
- [stopConsumer](API Reference - Exchange#stopConsumer)

### properties

- [initialized](API Reference - Exchange#initialized)


## [Queue class](API Reference - Queue)

The Queue class defines an AMQP queue. Normally only created from within a connection with `declareQueue()`.

### methods

- [constructor](API Reference - Queue#constructor)
- [delete](API Reference - Queue#delete)
- [close](API Reference - Queue#close)
- [bind](API Reference - Queue#bind)
- [unbind](API Reference - Queue#unbind)
- [publish](API Reference - Queue#publish)
- [rpc](API Reference - Queue#rpc)
- [startConsumer](API Reference - Queue#startConsumer)
- [stopConsumer](API Reference - Queue#stopConsumer)

### properties

- [initialized](API Reference - Queue#initialized)