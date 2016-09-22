# Scripted installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) using the scripted installation before proceeding.

For environments running on RedHat 7.x, you can use the scripted installation by running : 

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/cassandra/install-cassandra-monitoring.sh | bash -s (PATH_TO_CASSANDRA)

Substitute (PATH_TO_CASSANDRA) with the path to your Cassandra installation.

Example

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/cassandra/install-cassandra-monitoring.sh | bash -s /home/myuser/cassandra

# Manual installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) before proceeding.

You may manually configure Filebeat to pull the logs from your B2B Integrator installation.

To do so, download the [Cassandra prospector](https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/cassandra/prospector-cassandra.yml.txt) to your Filebeat configuration folder and substitute the CASSANDRA_DIR string to match the path of your Cassandra installation.

Once installed, you will need to restart the Filebeat service.
