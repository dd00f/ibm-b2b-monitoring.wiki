## 1 - Install Elastic Search, Logstash and Kibana

You can manually install each of those components, or leverage existing [docker images](https://github.com/deviantony/docker-elk) that install those components for you.

## 2 - Load the FileBeat elastic search index template

Download the elastic search [FileBeat index template](https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/elk/elastic-search-template/filebeat.template.json) and the [TopBeat index template](https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/elk/elastic-search-template/topbeat.template.json)

Import the file in Elastic Search using the command

    curl -XPUT 'http://localhost:9200/_template/profiler' -d@./filebeat.template.json
    curl -XPUT 'http://localhost:9200/_template/profiler' -d@./topbeat.template.json

## 3 - Load the Log Analysis sample dashboard in Kibana.

Within the kibana user interface, go in the "Settings" menu and import the [log visualizations](https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/elk/kibana-dashboard/log-visualizations.json) and the [log dashboard](https://raw.githubusercontent.com/dd00f/ibm-b2b-monitoring/master/com.ibm.b2b.monitoring/src/site/elk/kibana-dashboard/log-dashboard.json).

## 4 - Load the Logstash configuration

Create a folder in which you will store the Logstash configuration and copy all the [configuration files](https://github.com/dd00f/ibm-b2b-monitoring/tree/master/com.ibm.b2b.monitoring/src/site/elk/logstash-config) from this repository.

Configure Logstash to start with the "-f %CONFIG_FOLDER%" option and point the %CONFIG_FOLDER% to your configuration folder.

Logstash will now load all the configuration files in alphabetical order.

Note : If Logstash and Elastic Search are located on different server, you will need to modify the file [900-output-common.txt](https://github.com/dd00f/ibm-b2b-monitoring/blob/master/com.ibm.b2b.monitoring/src/site/elk/logstash-config/900-output-common.txt) to your desired server.
