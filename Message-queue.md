Why use message queues? What are the advantages and disadvantages of message queues? What are the advantages and disadvantages of Kafka, ActiveMQ, RabbitMQ, RocketMQ?
>  Business scenario. 

> Technical challenges  If you don’t use MQ, it may be very troublesome, but now you use MQ and bring it to you. Many benefits.

> You want to distribute your message to multiple services

> Decoupling
![](https://github.com/doocs/advanced-java/blob/main/docs/high-concurrency/images/mq-1.png)

>  Increase throughput

>  Split big tasks into smaller tasks

> Loose couple
How to ensure the high availability of the message queue?
How to ensure that messages are not re-consumed? (How to ensure the idempotence of message consumption)
