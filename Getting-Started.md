It's assumed that you have an AWS account prior to get started on this project. Please be aware that you would incur charges for EKS Control Plane and the EC2 instances for worker nodes as the setup uses multiple instances of type m4.xlarge. The following list summarizes the main activities involved in completing the project and will be explained in detail below.


1. Provisioning EKS Control Plane and worker nodes
2. Building Scala application 
3. Building docker container for Spark 
4. Building docker container for launchpod
5. Building docker container for Kafka producer
6. Deploying Kafka
7. Deploying Cassandra
8. Deploying launchpod as Spark Batch
9. Deploying launchpod as Spark Streaming
10. Demo Time


### 1. Provisioning EKS Control Plane and worker nodes
Follow [Getting started with Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html) to complete the setup for EKS cluster with worker nodes. Refer to deployment folder for the CloudFormation stacks I used to setup the cluster.
### 2. Building Spark application
Clone this repo on your machine and install sbt if you don't have it already. Perform the following steps to build the jars for spark streaming and spark batch
1. cd to spark/streaming_counts and run the following commands to build the jar for Spark Streaming
```
sbt package
sbt assembly
```
2. cd to spark/batch_averages and run the following command to build the jar for Spark batch
```
sbt package
```

### 3. Building docker container for Spark
It's assumed that you have docker, Kubectl, and AWS CLI installed on your client (development machine) already. You also need to have an account with docker registry or some other container registry. Download spark-2.4.0-bin-hadoop2.7.tgz(https://www.apache.org/dyn/closer.lua/spark/spark-2.4.0/spark-2.4.0-bin-hadoop2.7.tgz) and unpack it on your machine in some folder outside your cloned repo and perform the following steps:

1. cd to spark-2.4.0-bin-hadoop2.7
2. replace kubernetes/dockerfiles/spark/Dockerfile with deployment/spark/Dockerfile
3. mkdir --p apps/scripts
4. copy the following from step 2 to apps/scripts
spark/streaming_counts/target/scala-2.11/site_data-assembly-1.0.jar 
spark/batch_averages/target/scala-2.11/site_batch_2.11-1.0.jar 
5. copy deployment/spark/spark-defaults.conf to conf/
6. run the following commands to build the docker image and push it to the registry. You should use your own account id with the container registry in place of sontivr
```
docker build -t kubernetes/dockerfiles/spark/Dockerfile .
docker tag  spark-2.4.0-bin-hadoop2.7:latest sontivr/spark-2.4.0-bin-hadoop2.7:latest
docker push sontivr/spark-2.4.0-bin-hadoop2.7:latest
```
### 4. Building docker container for launchpod
In this step, we will be creating another container with additional components on top of the container we built in step 5 above. We will be using this container as a launch pod to trigger spark clusters in client mode. Perform the following steps the to build launchpod container. After the first command, you should get dropped to the container shell in /root folder. We will update the running container and commit the changes and save it as launchpod container.
```
docker run -it sontivr/spark-2.4.0-bin-hadoop2.7:latest bash
# install airflow
pip install airflow[hive]
mkdir /root/airflow/dags

# run the following commands from another session outside the container
docker ps # to get the container id
docker cp scripts/start_streaming_job.sh container_id:/opt/spark/apps/scripts/
docker cp scripts/start_spark_shell.sh container_id:/opt/spark/apps/scripts/
docker cp scripts/average_page.sh container_id:/opt/spark/apps/scripts/
docker cp scripts/spark_streaming container_id:/root
docker cp scripts/spark_batch container_id:/root
docker cp scripts/spark_shell container_id:/root
docker cp airflow/airflow_spark_dag.py container_id:/root/airflow/dags

# commit the changes made to the container and push the new container to the registry
docker commit container_id launchpod:latest
docker tag launchpod:latest sontivr/launchpod:latest
docker push sontivr/launchpod:latest

# stop the container
docker stop container_id
```
### 5. Building docker container for Kafka producer
Perform the following steps to build the container for Kafka producer
```
cd kafka # in your cloned repo
docker build -t kafka-producer:latest . 
docker tag kafka-producer:latest sontivr/kafka-producer:latest
docker push sontivr/kafka-producer:latest
```





To set up the application, you must have an AWS account set up to run it within the cloud. Clusters must be set up to match the configurations defined in the "Pipeline" section for Kafka, Spark and Cassandra. The guide used within the [pegasus](https://github.com/InsightDataScience/pegasus) documentation can be used to configure AWS onto your created clusters.

Once the clusters are up, install the following onto all m4.large clusters as per the pegasus documentation:
```
ssh
aws
environment
```

For the Kafka cluster, install and start:
```
zookeeper
kafka
```

For the Spark & Cassandra clusters, install and start:
```
hadoop
spark
cassandra
```

For the Spark batch cluster, install and start:
```
hadoop
start
```

## Kafka Setup
Use `peg ssh` on your Kafka cluster to SSH into the master node. Create the necessary "site_log" Kafka topic using the command:
```
/usr/local/kafka/bin/kafka-topics.sh --create --zookeeper localhost:2181 --topic site_topic --partitions 4 --replication-factor 2
```

Move the "kafka" folder from the repository folder into the home directory of the Kafka node you want to run the Kafka producer script from. Then, to run the producer script through `tmux`, run 
```
spawn_kafka_streams.sh IP_ADDRESS NUM_SPAWNS SESSION 
```
where IP_ADDRESS is the IP address of the desired Kafka broker, NUM_SPAWNS is the number of simulated producers, and SESSION is the session ID. To stop the Kafka stream through `tmux`, just run the command
```
tmux kill-session -t SESSION
```

## Cassandra & Spark Streaming Setup
Use `peg ssh` on your Spark & Cassandra cluster to SSH into the master node. Move the "spark" and "cassandra" folders from the repository folder into the home directory of the Spark node you want to run the Spark Streaming process from. 

### Cassandra
Run the Cassandra .cql file from the "cassandra" directory to set up the necessary keyspace and tables using:
```
cqlsh -f cassandra_schema.cql
```
### Spark Streaming
Within the "streaming_counts" folder, run these commands to build and assemble the Scala project:
```
sbt package
sbt assembly
```
Then, run the project by executing the script:
```
start_streaming_job.sh
```

## Spark Batch & Airflow Setup
Use `peg ssh` on your Spark batch cluster to SSH into the master node. Move the "spark" and "airflow" folders from the repository folder into the home directory of the Spark batch node you want to run the Spark batch process from. 

### Spark Batch
Within the "batch_averages" folder, just run the `sbt package` command to build the Scala project. To test the batch job for a single run without Airflow scheduling, run it by executing the script:
```
average_page.sh
```

### Airflow
Install Airflow by running the command
```
pip install airflow
```
Next, initialize the database that Airflow uses to store its metadata and start the webserver.
```
pip install airflow[hive]
airflow initdb
airflow webserver -p 8081
```
Edit the config file `~/airflow/airflow.cfg` so that `dags_folder=[path/to/airflow_spark_dag.py]`. Then, in your "airflow" directory, run the command to add your DAG to the list of Airflow DAGs
```
python airflow_spark_dag.py
```
You can check your list of DAGs using the `airflow list-dags` command. If your created DAG does not appear in the list, run the command `airflow resetdb` and then re-initialize the database and add the DAG again.

Finally, unpause the Spark DAG and run the scheduler to get the averages every minute:
```
airflow unpause sparkBatchMinute
airflow scheduler
```
