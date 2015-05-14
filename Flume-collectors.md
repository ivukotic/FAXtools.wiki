There are 3 flume collectors running at UC.

### IlijaCollector
collects summary monitoring stream sent by xrootd servers of several sites. These are sent as XML to a UDP port 90930, and collected by a flume instance listening on: hadoop-dev.mwt2.org:9931
The collected information is stored in HDFS (/user/ivukotic/IlijaCollector/)
Status of the flume service can be seen here: http://hadoop-dev.mwt2.org:34546/metrics

### CostCollector
HammerCloud based tests of the transfer rates between Analysis queues and FAX endpoints are sent to AMQ, GAE and this flume collector. 

The flume instance at University of Chicago source listens for JSON messages on port hadoop-dev.mwt2.org:18090, and stores into:
* log files: /var/log/CostCollector
* HDFS: /user/ivukotic/CostCollector.json/
* sends to CERN in AVRO format to: aianalytics01.cern.ch:18091

The UofC instance can be monitored here: http://hadoop-dev.mwt2.org:34545/metrics
