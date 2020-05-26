##### Table of Contents  

## Overview
I have installed the ELK stack 7.7 on Ubuntu 16.04.03 LTS. This machine is running as a VM under VMware Workstation. 

## Installation
Installation is pretty straightforward. 
* You can download Elasticsearch, Logstash and Kibana from [here. ](https://www.elastic.co/downloads/)
* For Ubuntu what we need are the *.deb packages. 
* To install a package: `sudo dpkg -i <deb_file>`
* **Note**: Kibana needs openjdk, so also install `sudo apt-get install openjdk-11-jre`
* After installation you can start each of them as a service:
```bash
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable <servicename>.service
sudo /bin/systemctl start <servicename>.service
#- Servicename can be elasticsearch, logstash and kibana 
```
## Configuration
### Elasticsearch configuration
Config file: `/etc/elasticsearch/elasticsearch.yml`
```
#- Setting this to access Elasticsearch from my host machine. 
network.host: 192.168.124.168
http.port: 9200
#- Added this to avoid "discovery errors"  when starting Elasticsearch. 
discovery.seed_hosts: []
```
### Logstash configuration

#### Logstash config file
For testing purposes it is best to change the following settings ` /etc/logstash/logstash.yml`:
```
config.reload.automatic: true
config.reload.interval: 3s
xpack.monitoring.enabled: false
```
This will ensure changes to your config file are reloaded automatically without having to restart logstash. Also, to minimize the configuration burden disable [xpack monitoring](//www.elastic.co/guide/en/logstash/current/monitoring-logstash.html). 
#### Log Ingest config file
Any type of log that you process using Logstash needs to have a config file. This will define the processing pipeline i.e. input, filter, and output. 

In my case, I placed the mft.conf file the `/etc/logstash/conf.d` directory. The mft.conf file uses the:
* _file_ input plugin - read files from a directory. 
* _json_ filter plugin - input file needs to be parsed as a JSON
* _elasticsearch_ output plugin - after you parse the JSON, send it to Elasticsearch for indexing. 
```
input{
        file {
                path => "/home/vagrant/elastic/mft/*.json"
                start_position => "beginning"
                sincedb_path => "/dev/null"
        }
}
filter {
  json {
        source => "message"
  }
}
output {
  elasticsearch {
    hosts => [ "192.168.124.168:9200" ]
    index => "mft"}
}
```
*Note*: 
You can also ingest files in logstash from the commandline. Something like:  
`cat 10.json | /usr/share/logstash/bin/logstash -f ./my.conf  --path.settings /etc/logstash`  

This looks elegant but I did not use it because:
* It was too slow. Basically this command has to bring up logstash, read the configs, process the logs and then shut itself down. 
* It conflicts with the logstash service if it's already running on your machine. (The conflict is resolvable though). 

### Kibana configuration
File: `/etc/kibana/kibana.yml`
```
#- To access Kibana from the host machine. 
server.host: "192.168.124.168"

#- IP of Elasticsearch. (To check: This can be localhost but I was getting some errors and did not fully troubleshoot)
elasticsearch.hosts: ["http://192.168.124.168:9200"]
```
## Loading the data
I wrote a simple bash script and set an alias for it. Whenever I run the script it:
* Deletes the existing index (mft) in Elasticsearch
* Copies the MFT JSON from the source folder
* Waits for logstash to do it's work
```bash
clear
work_dir="/home/vagrant/elastic/mft/"
inp_file="/mnt/mft/E_MFT_2020-05-25-17_54_25.bin.json"
idx_name="mft"

echo "Deleting json files from "$work_dir
/bin/rm -f $work_dir/*.json
echo "Deleting index mft"
curl -X DELETE "192.168.124.168:9200/"${idx_name}"?pretty"
echo "Copying json file"
/bin/cp -f $inp_file $work_dir
echo "Tailing logstash log"
tail -f /var/log/logstash/logstash-plain.log
```