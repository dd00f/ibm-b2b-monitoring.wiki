# Scripted installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) using the scripted installation before proceeding.

For environments running on RedHat 7.x, you can use the scripted installation by running : 

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/gm/install-gm-monitoring.sh | bash -s (PATH_TO_GM)

Substitute (PATH_TO_GM) with the path to your Global Mailbox liberty server. 

Example

    wget -O - https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/b2bimon/install-b2bi-monitoring.sh | bash -s /home/myuser/gm/wlp

# Manual installation

Note : you must [install Filebeat](https://github.com/dd00f/ibm-b2b-monitoring/wiki/Installing-Filebeat) before proceeding.

You may manually configure Filebeat to pull the logs from your Global Mailbox installation.

To do so, download the [Global Mailbox prospector](https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/repository/gm/prospector-gm.yml.txt) to your Filebeat configuration folder and substitute the GM_DIR string to match the path of your Global Mailbox installation.

Once installed, you will need to restart the Filebeat service.
