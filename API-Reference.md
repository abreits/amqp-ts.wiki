## [Connection class](API Reference - Connection)

The connection class defines the connection with the AMQP server.

### methods

- [constructor](API Reference - Connection#connection_constructor)
- [close](API Reference - Connection#connection_close)
- [declareExchange](API Reference - Connection#connection_declareExchange)
- [declareQueue](API Reference - Connection#connection_declareQueue)
- [completeConfiguration](API Reference - Connection#connection_completeConfiguration)
- [deleteConfiguration](API Reference - Connection#connection_deleteConfiguration)

### properties

- [initialized](API Reference - Connection#connection_initialized)


## [Exchange class](API Reference - Exchange)

The Exchange class defines an AMQP exchange. Normally only created from within a connection with `declareExchange()`.

### methods

- [constructor](API Reference - Exchange#exchange_constructor)
- [delete](API Reference - Exchange#exchange_delete)
- [close](API Reference - Exchange#exchange_close)
- [bind](API Reference - Exchange#exchange_bind)
- [unbind](API Reference - Exchange#exchange_unbind)
- [publish](API Reference - Exchange#exchange_publish)
- [rpc](API Reference - Exchange#exchange_rpc)
- [consumerQueueName](API Reference - Exchange#exchange_consumerQueueName)
- [startConsumer](API Reference - Exchange#exchange_startConsumer)
- [stopConsumer](API Reference - Exchange#exchange_stopConsumer)

### properties

- [initialized](API Reference - Exchange#exchange_initialized)


## [Queue class](API Reference - Queue)

The Queue class defines an AMQP queue. Normally only created from within a connection with `declareQueue()`.

### methods

- [constructor](API Reference - Queue#queue_constructor)
- [delete](API Reference - Queue#queue_delete)
- [close](API Reference - Queue#queue_close)
- [bind](API Reference - Queue#queue_bind)
- [unbind](API Reference - Queue#queue_unbind)
- [publish](API Reference - Queue#queue_publish)
- [rpc](API Reference - Queue#queue_rpc)
- [startConsumer](API Reference - Queue#queue_startConsumer)
- [stopConsumer](API Reference - Queue#queue_stopConsumer)

### properties

- [initialized](API Reference - Queue#queue_initialized)