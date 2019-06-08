<a href="https://github.com/johnwang7273/Demo/wiki">Kafka deplyed in Docker - message flowed from producer to consumer!</a><br/>
<a href="https://github.com/johnwang7273/Demo/wiki/Kafka-Broker-runtime-and-Producer-Consumer-interaction">Kafka Broker runtime and Producer Consumer interaction</a><br/>
<a href="https://github.com/johnwang7273/Demo/wiki/Producer-Topic-Consumer-overiew">Producer-Topic-Consumer-overiew</a><br/>  

## Install/Deploy Kafka within a docker - a simple demo
Run command "docker-compose up" with provided docker-compose.yml
You should see screen:
![kafaka-zooker-up.png](https://github.com/johnwang7273/Demo/blob/master/kafaka-zooker-up.png)

# examine the docker contains
~~~~
$ docker ps -a
CONTAINER ID        IMAGE                           COMMAND                  CREATED             STATUS
             PORTS                                  NAMES
4e2ca285ad61        wurstmeister/kafka:2.11-2.0.0   "start-kafka.sh"         42 minutes ago      Up 42 minutes
             0.0.0.0:9092->9092/tcp                 rbc_kafka_1
fdd83d20f5f3        wurstmeister/zookeeper:3.4.6    "/bin/sh -c '/usr/sb…"   42 minutes ago      Up 42 minutes
             22/tcp, 2181/tcp, 2888/tcp, 3888/tcp   rbc_zookeeper_1
~~~~
Notice kafka container id is 4e2ca285ad61        

## Create a topic
~~~~
$ docker exec -it 4e2ca285ad61 bash
root@4e2ca285ad61:/opt/zookeeper-3.4.6#
bash-4.4# cd /opt/kafka_2.11-2.0.0/bin
bash-4.4# ./kafka-topics.sh --zookeeper zookeeper:2181 --create --replication-factor 1 --partitions 1 --topic test
Created topic "test".
~~~~

## Publish messages
Note: for simplicity, here used Kafka node directly to mimic a publisher
~~~~
#./kafka-console-producer.sh --broker-list localhost:9092 --topic test
>this is a test message line
>this is second line
~~~~
![kafaka-zooker-up.png](https://github.com/johnwang7273/Demo/blob/master/topic-producer.png)

## Consume messages
Note: for simplicity, here used Kafka node directly to mimic a Consumer
Start a new shell.
~~~~
$ docker exec -it 4e2ca285ad61 bash
root@4e2ca285ad61:/opt/zookeeper-3.4.6#
bash-4.4# cd /opt/kafka_2.11-2.0.0/bin
#./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
this is a test message line
this is second line
~~~~
![kafaka-zooker-up.png](https://github.com/johnwang7273/Demo/blob/master/Consumer-window.png)