<a href="https://github.com/johnwang7273/Demo/wiki">Kafka deplyed in Docker - message flowed from producer to consumer!</a><br/>
<a href="https://github.com/johnwang7273/Demo/wiki/Kafka-Broker-runtime-and-Producer-Consumer-interaction">Kafka Broker runtime and Producer Consumer interaction</a><br/>
<a href="https://github.com/johnwang7273/Demo/wiki/Producer-Topic-Consumer-overiew">Producer-Topic-Consumer-overiew</a><br/>  

# The deployed Kafka broker run time including zooker and Kafka components. 
Here is the yml:
~~~~
version: '2'

services:

  zookeeper:
    image: wurstmeister/zookeeper:3.4.6
    expose:
    - "2181"

  kafka:
    image: wurstmeister/kafka:2.11-2.0.0
    depends_on:
    - zookeeper
    ports:
    - "9092:9092"
    environment:
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
~~~~

## Deployed kafka runtime image layers
Below diagram shows the image layers structure
![](https://github.com/johnwang7273/Demo/blob/master/image-layers.png)

After deploy, we will have a basic kafka broker runtime like this:

### **Note:** 
To simple the data flow demo, i just run the consumer/producer process inside the kafka container. Actually, the producer and consumer can be anywhere, can be sit in completely different network. See beleow section [where the producer consumer can be](#where-producer-consumer-can-be)

![](https://github.com/johnwang7273/Demo/blob/master/Comonent.png)

## Let the publisher and consume connect (simplified)
After kafka admin create topics and set ACLs, publisher/consumer then stream data to the deployed kafka topic. Kafka will broker/manage the topic messages later on
![](https://github.com/johnwang7273/Demo/blob/master/sequence.png)


## where producer consumer can be
In this deployment, it opens possibility to adapts any producer/consumers. 
- Reside in Docker container
- Reside in host directly
- Reside out of host

![](https://github.com/johnwang7273/Demo/blob/master/kafkaclients%20.png)
