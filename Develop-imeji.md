# Configure imeji with Eclipse

## clone imeji 
git clone https://github.com/MPDL/imeji.git

## Import in eclipse as a maven project

## Install Tomcat8.5.x: 
- download it, 
- add new server in eclipse (tomcat 9 as 8.5 can not be found) and set lauch config:
  -server -Xms4086m -Xmx4086m -Djava.awt.headless=true -XX:+UseConcMarkSweepGC -XX:+CMSParallelRemarkEnabled -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=C:\Users\saquet\Documents\java_dump
- set "Use tomcat Installation"
- optionally edit server.xml:
    URIEncoding="UTF-8" compression="on" compressableMimeType="text/html,text/xml,text/plain,text/css,application/x-javascript,application/xml,application/javascript,application/json,application/xhtml+xml"

## Install elasticsearch 2.3.x
- Enter a name for the cluster in elasticsearch.yml
- install plugin analysis-icu:
- /usr/share/elasticsearch/bin/plugin install analysis-icu
  
## Download and install Imagemagick
Note: `convert` must be installed

## Add imeji.properties in tomcat_home/conf 
- Donwload from here https://github.com/MPDL/imeji/blob/dev/src/main/resources/imeji.properties
- edit elastic.cluster.name with the name of the cluster
- enter imagemagick path (where `convert`is)

## start tomcat in eclipse