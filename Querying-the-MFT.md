## Overview
Having the MFT parsed into JSON provides some easy options to query it. This page talks about some approaches we can take to analyze the MFT JSON data. 

## Querying with Elastic Stack
Elasticsearch, Logstash and Kibana provide an easy way to ingest JSON and run queries against the data. The key challenge is to have a robust data model which is documented **TODO** here. 

The following pages in this Wiki provide information on using Elastic Stack:
* Elastic Stack [setup](https://github.com/diyinfosec/mft2json/wiki/Setting-up-Elastic-Stack)
* [Loading](https://github.com/diyinfosec/mft2json/wiki/Loading-the-MFT-json-to-Elastic-Stack) the MFT json to ES. 

## Other approaches 
* [jq/jshon](https://asciinema.org/a/29298)
* Splunk
* Using Python - A simple example would be:  
`head -1 mft_parsed.json | python -c 'import sys, json; print json.load(sys.stdin)["mft_id"]'`  
 Of course, we can add some Pandas, numpy to it make the MFT into a dataframe et al. Will try it out sometime. 


