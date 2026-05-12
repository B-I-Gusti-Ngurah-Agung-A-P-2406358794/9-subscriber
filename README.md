Readme 9-Subscriber
I Gusti Ngurah Agung A P 2406358794

# a. What is amqp?
AMQP (Advanced Message Queuing Protocol) is an open-standard, application-layer protocol designed for message-oriented middleware.

It is a communication protocol used for sending messages between applications or services, especially in distributed systems. AMQP helps different programs exchange data reliably through a message broker such as RabbitMQ.

# b. What does it mean? guest:guest@localhost:5672 , what is the first guest, and what is the second guest, and what is localhost:5672 is for?

In the connection string:
amqp://guest:guest@localhost:5672

The first guest is the username used to log into the AMQP server.
The second guest is the password for that username.
localhost means the AMQP server is running on the same computer as the program.
5672 is the default port number used by AMQP services such as RabbitMQ to accept connections. It is the port rabbitmq listens to.