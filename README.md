# An One-Stop of Setup and Configuration in the Microsoft Windows Subsystem for Linux (WSL) - UBuntu 24.04 LTS

Data engineering involves building systems to collect and utilize data. This data typically supports subsequent analysis and data science, often incorporating machine learning. Making data usable generally requires significant computational resources, storage, and processing. In essence, data engineering is the design and development of systems that allow individuals to gather and analyze raw data from diverse sources and formats. This website provides a one-stop setup and configuration for the system using Microsoft WSL. Hereby, the website has also incorporated a suite of distributed-ready open source software and guided exploration through selected application samples in the following setup sections.

| Section (Tested with [WSL2](https://learn.microsoft.com/en-us/windows/wsl/) and [Ubuntu](https://ubuntu.com/) 24.04 LTS) | Windows 7 | Windows 10 | Windows 11 |
|---|---|---|---|
| A. [Remove/Setup WSL with Ubuntu](wsl_setup.md) | ❌ | ✔ | ✔ |
| B. [Running Ubuntu on WSL](wsl_ubuntu.md) | ❌ | ✔ | ✔ |
| C. [Backup the Distro on WSL](wsl_backup.md) | ❌ | ✔ | ✔ |
| D. [Restore (Import) the Distro on WSL](wsl_restore.md) | ❌ | ✔ | ✔ |

#### Note for Apple MacOS users
If you are using Apple machines (MacBooks and iMacs with Intel/Apple Silicon processor), you may need to install [VMware Fusion Pro](https://blogs.vmware.com/cloud-foundation/tag/desktop-hypervisor/) (Free for educational and personal use) to virtualize Ubuntu 24.04.x. You can find the specific 24.04.x installer at https://ubuntu.com/download/alternative-downloads. After completing the Ubuntu setup, follow the same instructions in Sections E to Z to set up the required environment.

| Setup Section (Tested with [OpenJDK](https://openjdk.org/) 17 LTS) | Required Framework and Software Combinations |
|---|---|
| E. [Hadoop](wsl_hadoop.md)| [Apache Hadoop](https://hadoop.apache.org/) 3.4.3| 
| F. [HDFS File Operations and MapReduce](wsl_hdfs.md) | [Apache Hadoop](https://hadoop.apache.org/) 3.4.3 | 
| G. [Spark, PySpark Shell, Spark SQL and JupyterLab](wsl_pyspark.md) | [Apache Spark](https://spark.apache.org/) 4.0.5 | 
| H. [Spark and Machine Learning](wsl_pyspark_ml.md) | [Apache Spark](https://spark.apache.org/) 4.0.5 with Scala 2.13.16 |  
| I. [Spark and Visualisation](wsl_pyspark_viz.md) | [Apache Spark](https://spark.apache.org/) 4.0.5 with Scala 2.13.16 | 
| J. [Kafka](wsl_kafka.md) | [Apache Kafka](https://kafka.apache.org/) 4.3.2 | 
| K. [HBase](wsl_hbase.md) | [Apache HBase](https://hbase.apache.org/) 3.0.0 |
| L. [HappyBase with HBase Thrift](wsl_happybase.md) | [HappyBase](https://happybase.readthedocs.io/) 1.2.0 | 
| M. [Hive with Tez and MySQL](wsl_hive.md) | [Apache Hive](https://hive.apache.org/) 4.1.0 with [Apache Tez](https://tez.apache.org/) 0.10.5 and [MySQL](https://www.mysql.com/downloads/) 8.0.46 |
> Needed Web browser, constant Internet connection, [SSH](https://en.wikipedia.org/wiki/Secure_Shell) and [PDSH](https://github.com/chaos/pdsh), [Python](https://www.python.org/) 3.12.x (tested 3.12.3).
>
> **Optional**: To restore from the pre-setup WSL distro, download the required release from the URL https://github.com/choojun/wsl/releases and follow the steps in Section D after identifying your Ubuntu version.

-----------------------------------------------------------



## Todo AFTER the Setup

### 1: To START all services ![exclamation_mark](https://github.com/choojun/choojun.github.io/assets/6356054/dd0eeedb-feac-476d-a69c-6a0aa31d4159)
Assuming you have successfully set up all the required framework and software listed above, run the following commands on your setup or restored WSL distro, e.g. **at the beginning of every practical**.

> [!NOTE]
> **Session 1**

#### Step 1.1. Start the SSH, HDFS and YARN services.
   ~~~bash
   tarumt@MyPC:~$ su - hduser
   hduser@MyPC:~$ cd ~
   hduser@MyPC:~$ sudo service ssh start
   hduser@MyPC:~$ service ssh status
   hduser@MyPC:~$ ~/hadoop3/sbin/start-dfs.sh
   hduser@MyPC:~$ ~/hadoop3/sbin/start-yarn.sh
   hduser@MyPC:~$ jps
   ~~~
   > <img width="28" height="25" alt="o5" src="https://github.com/user-attachments/assets/0ef39d71-d3a0-4088-99d1-0d2861a016df" /> Six (6) active services can be observed, including jps, **DataNode**, **NameNode**, **SecondaryNameNode**, **NodeManager**, **ResourceManager**. <br>
   > <img width="28" height="25" alt="o5" src="https://github.com/user-attachments/assets/0ef39d71-d3a0-4088-99d1-0d2861a016df" /> Self-check: <br>
   > **HDFS web UI** - http://localhost:9870 <br>
   > It inspects the HDFS's storage capacity, DataNode health, and block replication status, allowing administrators to browse the HDFS directory namespace and view file system logs via the HDFS NameNode Interface. <br>
   > **YARN web UI** - http://localhost:8088/ <br>
   > It  tracks cluster compute metrics like CPU and memory allocation, monitors the status of worker NodeManagers, and manages running or completed processing applications (Spark or MapReduce) through the YARN ResourceManager Interface.
   >
   > You may start using the **Jupyter Lab**, **PySpark Interactive Shell** and **Python** to manipulate HDFS.
   > ~~~bash
   > hduser@MyPC:~$ cd ~
   > hduser@MyPC:~$ source de-test/de-test-venv/bin/activate
   > (de-test-venv) hduser@MyPC:~$ jupyter lab
   > (de-test-venv) hduser@MyPC:~$ pyspark --executor-cores 4
   > Welcome to
   >        ____              __
   >       / __/__  ___ _____/ /__
   >      _\ \/ _ \/ _ `/ __/  '_/
   >     /__ / .__/\_,_/_/ /_/\_\   version 4.0.5
   >        /_/
   >  
   > Using Python version 3.12.3 (main, Aug 31 2026 10:18:26)
   > Spark context Web UI available at http://172.31.77.100:4040
   > Spark context available as 'sc' (master = local[*], app id = local-1795359497285).
   > SparkSession available as 'spark'.
   > >>>
   > >>> exit()
   > (de-test-venv) hduser@MyPC:~$ deactivate
   > hduser@MyPC:~$

#### Step 1.2. Start the Kafka service.
   ~~~bash
   hduser@MyPC:~$ cd ~
   hduser@MyPC:~$ KAFKA_CLUSTER_ID="$(~/kafka/bin/kafka-storage.sh random-uuid)"
   hduser@MyPC:~$ ~/kafka/bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c ~/kafka/config/server.properties
   hduser@MyPC:~$ ~/kafka/bin/kafka-server-start.sh ~/kafka/config/server.properties
   ~~~
   > You may start using the Kafka service in the **Linux shell (e.g. Bash)**, the **PySpark interactive shell**, and **Python**.
   > 
   > Start a new session, i.e. known as Session 2, to issue the command jps. <br>
   > <img width="28" height="25" alt="o5" src="https://github.com/user-attachments/assets/0ef39d71-d3a0-4088-99d1-0d2861a016df" /> Seven (7) active services can be observed, including jps, DataNode, NameNode, SecondaryNameNode, NodeManager, ResourceManager, **kafka**. <br>

> [!NOTE]
> **Session 2**

#### Step 1.3. Start the ZooKeeper, Hbase and HBase Thrift services.
   ~~~bash
   hduser@MyPC:~$ cd ~
   hduser@MyPC:~$ ~/hbase/bin/hbase-daemon.sh start zookeeper
   hduser@MyPC:~$ ~/hbase/bin/start-hbase.sh
   hduser@MyPC:~$ ~/hbase/bin/hbase thrift start -p 9090 &
   hduser@MyPC:~$ jps
   ~~~
   > <img width="28" height="25" alt="o5" src="https://github.com/user-attachments/assets/0ef39d71-d3a0-4088-99d1-0d2861a016df" /> Eleven (11) active services can be observed, including jps, DataNode, NameNode, SecondaryNameNode, NodeManager, ResourceManager, kafka, **HQuorumPeer**, **HMaster**, **HRegionServer**, **ThriftServer**. <br>
   > <img width="28" height="25" alt="o5" src="https://github.com/user-attachments/assets/0ef39d71-d3a0-4088-99d1-0d2861a016df" /> Self-check: <br>
   > **HBase web UI** - http://localhost:16010 <br>
   > It monitors infrastructure health, region distribution, server loads, compaction queues, and low-latency read/write performance across Master and RegionServers.
   >
   > You may start using both **HBase Shell** and **Python** (via **HappyBase**) to manipulate records in HBase.
   > ~~~bash
   > hduser@MyPC:~$ cd ~
   > hduser@MyPC:~$ ~/hbase/bin/hbase shell
   > hbase(main):001:0>
   > hbase(main):002:0>
   > ~~~
   > To stop the HBase Shell, use either command **exit**.

#### Step 1.4. Start the YARN Timeline Server and HTTPD services.
   ~~~bash
   hduser@MyPC:~$ cd ~
   hduser@MyPC:~$ ~/hadoop3/bin/yarn --daemon start timelineserver
   hduser@MyPC:~$ jps
   hduser@MyPC:~$ sudo systemctl start apache2
   hduser@MyPC:~$ sudo systemctl status apache2
   ~~~
   > <img width="28" height="25" alt="o5" src="https://github.com/user-attachments/assets/0ef39d71-d3a0-4088-99d1-0d2861a016df" /> Twelve (12) active services can be observed, including jps, DataNode, NameNode, SecondaryNameNode, NodeManager, ResourceManager, kafka, HQuorumPeer, HMaster, HRegionServer, ThriftServer, **ApplicationHistoryServer**. <br>
   > <img width="28" height="25" alt="o5" src="https://github.com/user-attachments/assets/0ef39d71-d3a0-4088-99d1-0d2861a016df" /> Self-check: <br>
   > **Tez web UI** - http://localhost/tez-ui/ <br>
   > It visualises [Directed Acyclic Graphs (DAGs)](https://en.wikipedia.org/wiki/Directed_acyclic_graph), vertices, tasks, data transfer edges, and resource bottlenecks for Tez jobs.

#### Step 1.5. Start the HiveServer2
   ~~~bash
   hduser@MyPC:~$ cd ~
   hduser@MyPC:~$ sudo systemctl start mysql
   hduser@MyPC:~$ sudo systemctl status mysql
   hduser@MyPC:~$ ~/hive/bin/hiveserver2
   hduser@MyPC:~$ jps
   ~~~
   > Start a new session, i.e. known as Session 3, to issue the command jps. You should start your practical exercises in the new Section 3. <br>
   > <img width="28" height="25" alt="o5" src="https://github.com/user-attachments/assets/0ef39d71-d3a0-4088-99d1-0d2861a016df" /> Thirteen (13) active services can be observed, including jps, DataNode, NameNode, SecondaryNameNode, NodeManager, ResourceManager, kafka, HQuorumPeer, HMaster, HRegionServer, ThriftServer, ApplicationHistoryServer, **RunJar**. <br>
   > <img width="28" height="25" alt="o5" src="https://github.com/user-attachments/assets/0ef39d71-d3a0-4088-99d1-0d2861a016df" /> Self-check: <br>
   > **HiveServer2 web UI** - http://localhost:10002 <br>
   > It tracks client connections (JDBC/Beeline), session handles, active/completed SQL queries, and execution plans at the Hive service level.
   >
   > You may start using both **Beeline Interactive Shell** and **Python** (via **PyHive**) to manipulate records io Hive
   > ~~~bash
   > hduser@MyPC:~$ cd ~
   > hduser@MyPC:~$ ~/hive/bin/beeline
   > Beeline version 4.1.0 by Apache Hive
   > beeline> !connect jdbc:hive2://
   > Connecting to jdbc:hive2://
   > Enter username for jdbc:hive2://: APP
   > Enter password for jdbc:hive2://: mine
   > Hive Session ID = ae91436a-bdad-431b-afd7-440e9fe20cdb
   > Connected to: Apache Hive (version 4.1.0)
   > Driver: Hive JDBC (version 4.1.0)
   > Transaction isolation: TRANSACTION_REPEATABLE_READ
   > 0: jdbc:hive2://>
   > ~~~
   > To stop the Beeline, use either command **!q** (after login Beeline) or **Ctrl-c** (before login Beeline).



### 2: To STOP all services ![exclamation_mark](https://github.com/choojun/choojun.github.io/assets/6356054/dd0eeedb-feac-476d-a69c-6a0aa31d4159)
Assuming you have successfully set up all the required framework and software listed above, run the following commands on your setup or restored WSL distro, e.g. **at the end of every practical**.

> [!NOTE]
> **Session 2**

#### Step 2.1. Use Ctrl-c to stop HiveServer2 in Section 2 (Step 1.5).
   ~~~bash
   hduser@MyPC:~$ jps
   ~~~
   > In Section 2, you will observe that the **RunJar** service has terminated after this step. There are 12 other services running in the background, including jps.

#### Step 2.2. Stop the YARN Timeline Server and HTTPD services in Section 2 (Step 1.4).
   ~~~bash
   hduser@MyPC:~$ cd ~
   hduser@MyPC:~$ sudo systemctl stop apache2
   hduser@MyPC:~$ sudo systemctl status apache2
   hduser@MyPC:~$ ~/hadoop3/bin/yarn --daemon stop timelineserver
   hduser@MyPC:~$ jps
   ~~~
   > In Section 2, you will observe that the **ApplicationHistoryServer** service has terminated after this step. There are 11 other services running in the background, including jps.

#### Step 2.3. Continue to stop the Thrift service using the identified pid in Section 2 (Step 1.3).
   ~~~bash
   hduser@MyPC:~$ ps -aux | grep 9090
   hduser    9441  1.5  3.1 2928716 152960 pts/2  Sl   07:46   0:05
   hduser@MyPC:~$ kill 9441
   hduser@MyPC:~$ jps
   ~~~
   > In Section 2, you will observe that the **ThriftServer** service has terminated after this step. There are 10 other services running in the background, including jps.

#### Step 2.4. Continue to stop the Hbase and ZooKeeper services in Section 2 (Step 1.3).
   ~~~bash
   hduser@MyPC:~$ cd ~
   hduser@MyPC:~$ ~/hbase/bin/stop-hbase.sh
   hduser@MyPC:~$ ~/hbase/bin/hbase-daemon.sh stop zookeeper
   hduser@MyPC:~$ jps
   ~~~
   > In Section 2, you will observe that the **HMaster**, **HRegionServer**, **HQuorumPeer** services have terminated after this step. There are 7 other services running in the background, including jps.

> [!NOTE]
> **Session 1**

#### Step 2.5. Use Ctrl-c to stop Kafka in Section 1 (Step 1.2).
   ~~~bash
   hduser@MyPC:~$ jps
   ~~~
   > Optionally, use the following command to stop Kafka in Session 2.
   > ~~~bash
   > hduser@MyPC:~$ cd ~
   > hduser@MyPC:~$ ~/kafka/bin/kafka-server-stop.sh
   > hduser@MyPC:~$ jps
   > ~~~
   > In Section 1, you will observe that the **Kafka** service has terminated after this step. There are 6 other services running in the background, including jps.


#### Step 2.6. Continue to stop the YARN and HDFS services in Section 1 (Step 1.1).
   ~~~bash
   hduser@MyPC:~$ cd ~
   hduser@MyPC:~$ ~/hadoop3/sbin/stop-yarn.sh
   hduser@MyPC:~$ ~/hadoop3/sbin/stop-dfs.sh
   hduser@MyPC:~$ jps
   hduser@MyPC:~$ sudo service ssh start
   hduser@MyPC:~$ service ssh status
   ~~~
   > In Section 1, you will observe that the **NodeManager**, **ResourceManager**, **DataNode**, **NameNode**, **SecondaryNameNode** services have terminated after this step. There is 1 remaining background service running, namely jps. <br>
   > Congratulations! You have terminated all services. You may now proceed to exit all active sections.
-----------------------------------------------------------


## References:
https://learn.microsoft.com/en-us/windows/wsl/
https://ubuntu.com/
https://hadoop.apache.org/
https://openjdk.org/
https://spark.apache.org/
https://www.scala-lang.org/
https://kafka.apache.org/
https://hbase.apache.org/
https://happybase.readthedocs.io/
https://thrift.apache.org/
https://hive.apache.org/
https://db.apache.org/derby/
https://jupyter.org/
https://www.python.org/


https://www.wikipedia.org/
https://www.tablesgenerator.com/
https://www.kaggle.com/datasets/moxxis/harry-potter-lstm
https://linuxiac.com/windows-subsystem-for-linux-explained-wsl-wsl2/
https://web.facebook.com/groups/1073126727485389/posts/1624393212358735


