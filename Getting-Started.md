It's assumed that you have an AWS account prior to get started on this project. Please be aware that you would incur charges for EKS Control Plane and the EC2 instances for worker nodes as the setup uses multiple instances of type m4.xlarge. The following list summarizes the main activities involved in completing the project and will be explained in detail below.


1. Provisioning EKS Control Plane and worker nodes
2. Building Scala application 
3. Building docker container for Spark 
4. Building docker container for launchpod
5. Building docker container for Kafka producer
6. Deploying Kafka
7. Deploying Cassandra
8. Setup service accounts for Spark
9. Demo Time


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
5. copy spark/spark-defaults.conf to conf/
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
### 6. Deploying Kafka
As of this writing, following the instructions from [here](https://docs.confluent.io/current/installation/installing_cp/cp-helm-charts/docs/index.html) to deploy Kafka using helm charts from [github](https://github.com/confluentinc/cp-helm-charts) doesn't not work because of some [issue](https://github.com/confluentinc/cp-helm-charts/issues/205) with zookeeper configuration. Follow the below instructions to install Kafka and to create site_log topic.
```
git clone https://github.com/confluentinc/cp-helm-charts
cp deployment/kafka/values.yaml cp-helm-charts
cp deployment/kafka/statefulset.yaml cp-helm-charts/charts/cp-zookeeper/templates/statefulset.yaml
helm install cp-helm-charts --name my-confluent-oss -f ./cp-helm-charts/values.yaml
kafka-topics --create --topic site_log --zookeeper my-confluent-oss-cp-zookeeper:2181 --replication-factor 1 --partitions 6
```
### 7. Deploying Cassandra
Execute the following commands to deploy Cassandra and to create tables. Refer to [Deploying Cassandra with Stateful sets](https://kubernetes.io/docs/tutorials/stateful-application/cassandra/) for more details.
```
# from your cloned repo
kubectl create -f deployment/cassandra/cassandra-service.yaml  
kubectl create -f deployment/cassandra/cassandra-statefulset.yaml
kubectl create -f deployment/cassandra/cassandra-pdb.yaml
kubectl create -f deployment/cassandra/cassandra-client-service.yaml

# Create tables
cqlsh -f cassandra/cassandra_schema.cql 
```
### 8. Setup service accounts for Spark
Execute the following commands to create service accounts for launchpod and Spark driver
```
# for launchpod
kubectl create serviceaccount spark-sa 
kubectl create rolebinding spark-sa-rb --clusterrole=admin --serviceaccount=default:spark-sa 

# for Spark driver
kubectl create serviceaccount spark-sa-dr -n spark1
kubectl create rolebinding spark-sa-dr-rb --clusterrole=edit --serviceaccount=default:spark-sa-dr 
```
### 9. Demo Time
The screen recording of the pipeline in action is available [here](https://youtu.be/Mec7F5CQqa8). 
```
# run the following command in a shell to start ingesting weblog messages to site_log kafka topic
kubectl run kafka-producer -it  --image=sontivr/kafka-producer:latest  -- python ./producer.py my-confluent-oss-cp-kafka 

# Issue the following command in a separate window to start Spark batch
kubectl run spark-batch -it --rm=true --image=sontivr/launchpod --serviceaccount='spark-sa' --env="CASSANDRA_HOST=cassandra-cs" --env="EXECUTOR_COUNT=6" -- /root/spark_batch

# Issue the following command in a separate window to get access to Airflow gui from your machine.  
# Then unpause sparkBatchMinute job from localhost:8081. Use your pod name on the command.
kubectl port-forward spark-batch-b5fbcbd5-glvj9 8081:8081

# Issue the following command from a separate window to start Spark Streaming
kubectl run spark-stream -it --rm=true --image=sontivr/launchpod --serviceaccount='spark-sa' --env="CASSANDRA_HOST=cassandra-cs" --env="EXECUTOR_COUNT=6" -- /root/spark_streaming

# Issue the following command in a separate window to get access to Spark Streaming gui from your machine
# The pod name on your setup will most likely end with a different string of characters.
kubectl port-forward spark-stream-b5fbcbd5-glvj9 4000:4000

In a couple of minutes, you should be able to see site_log.raw_data and site_log.page_averages tables in cassandra getting populated. You can also watch the activity on Spark Streaming GUI.
```