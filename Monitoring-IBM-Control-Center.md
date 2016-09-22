# Scripted installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) using the scripted installation before proceeding.

For environments running on RedHat 7.x, you can use the scripted installation by running : 

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/ccmon/install-cc-log-monitoring.sh | bash -s (PATH_TO_ICC)

Substitute (PATH_TO_ICC) with the path to your IBM Control Center environment. 

Example

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/ccmon/install-cc-log-monitoring.sh | bash -s /home/myuser/controlcenter

# Manual installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) before proceeding.

You may manually configure Filebeat to pull the logs from your IBM Control Center installation.

To do so, download the [Control Center prospector](https://github.com/dd00f/ibm-b2b-monitoring/blob/master/com.ibm.b2b.monitoring/src/site/repository/ccmon/prospector-cc.yml.txt) to your Filebeat configuration folder and substitute the CC_DIR string to match the path of your Control Center installation.

Once installed, you will need to restart the Filebeat service.
