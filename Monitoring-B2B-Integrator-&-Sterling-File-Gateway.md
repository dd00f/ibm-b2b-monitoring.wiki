# Scripted installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) using the scripted installation before proceeding.

For environments running on RedHat 7.x, you can use the scripted installation by running : 

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/b2bimon/install-b2bi-monitoring.sh | bash -s (PATH_TO_B2BI)

Substitute (PATH_TO_B2BI) with the path to your B2Bi environment. 

Example

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/b2bimon/install-b2bi-monitoring.sh | bash -s /home/myuser/b2bi

# Manual installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) before proceeding.

You may manually configure Filebeat to pull the logs from your B2B Integrator installation.

To manually configure Filebeat to monitor the B2Bi logs, download the [B2Bi prospector](https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/b2bimon/prospector-b2bi.yml.txt) to your Filebeat configuration folder and substitute the B2BI_DIR string to match the path of your B2Bi installation.

Once installed, you will need to restart the Filebeat service.
