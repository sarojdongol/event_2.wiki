------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ 
**Challenge Details:(email address: syd-ana-l2h@amazon.com)**

Kafka version = 2.1.1
Instance Type =  t2.xlarge

Use following configuration detail:

log-directory use = /home/ec2-user/kafka-log
broker port    = 9092
 
1. Setup Kafka cluster with 2 nodes.

Broker 1    Install  zookeeper server and kafka server.
	    broker-id 0.
            Run the  both services.

Broker 2    Install kafka server 
	    configure it to use zookeeper server  running in broker 1.
            Run the kafka server. 	

Provide output of following command and attach screen shot(must) in your email. 

**./zookeeper-shell.sh  zookeeper-server-IP:2181**

**command to execute : ls /brokers/ids**

2. Create a kafka topic **"learnkafka"** with 1 parition and replication factor 3

Provide output of describe topic command:

3. Use producer sample from github to write into kafka topic "learnkafka"


4. Now subscribe the **"learnkafka"**  topic and  filter records with TICKER symbol **"AMZN"**  and publish it  to another topic **"transformedrecord"**

5. Send your command history from both the broker nodes and screenshot of the same. 

**command:**
**$history **
**$ps -aux | egrep -i "zookeeper|kafka"**
[04/15/19 06:03 PM] Gade, Kishore: eifjccgifndjfnnrjljkfngjhrnrtfthnivbluhndldn
eifjccgifndjjrgcjinkgrijkbjuguhntehijjtenbgr
