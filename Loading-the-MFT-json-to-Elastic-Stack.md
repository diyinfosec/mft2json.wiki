## Overview
If you have setup the Elastic Stack already, you just need copy the JSON to the logstash ingestion directory and it will do the rest of the work. 

## Example
For my testing, I wrote a simple bash script and set an alias for it. Whenever I run the script it:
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