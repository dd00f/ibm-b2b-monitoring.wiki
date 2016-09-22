# Scripted installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) using the scripted installation before proceeding.

For environments running on RedHat 7.x, you can use the scripted installation by running : 

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/zookeeper/install-zookeeper-monitoring.sh | bash -s (PATH_TO_ZK)

Substitute (PATH_TO_ZK) with the path to your Zookeeper installation.

Example

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/zookeeper/install-zookeeper-monitoring.sh | bash -s (PATH_TO_ZK) /home/myuser/zookeeper

# Manual installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) before proceeding.

You may manually configure Filebeat to pull the logs from your Zookeeper installation.

To do so, download the [Zookeeper prospector](https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/zookeeper/prospector-zookeeper.yml.txt) to your Filebeat configuration folder and substitute the ZOOKEEPER_DIR string to match the path of your Zookeeper installation.

Once installed, you will need to restart the Filebeat service.
