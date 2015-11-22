This Angular JS web site can be used to monitor remote Active MQ servers. It displays basically the same information as the old ActiveMQ console written in JSP but using more modern technologies.

Simply deploy the AMQC folder in a running web site, and browse the index.html file from any recent web browser.

It should work with the recent releases of Active MQ (Without authentication). It uses the Jolokia API in order to retrieve the broker information and stomp on a web socket to connect a client to the broker.

To be done:

 * Add the missing functions such as create a queue, a durable consumer
 * Add the basic http authentication option

