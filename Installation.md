# Installation for Debian Server

_Supported Debian version: 8 (Jessie)_

**Install Elasticsearch**

    wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
    echo "deb http://packages.elastic.co/elasticsearch/2.x/debian stable main" >> /etc/apt/sources.list.d/elastic-2.x.list

    apt-get update
    apt-get install elasticsearch=2.3.2


**Add MPDL repository**

    wget -qO - http://repository.mpdl.mpg.de/MPDL.gpg.key | apt-key add -
    echo "deb http://repository.mpdl.mpg.de/ Jessie main" >> /etc/apt/sources.list.d/mpdl-repo.list

**Install imeji**

    apt-get update
    apt-get install imeji

__Note:__ imeji will check if Java 1.8 from Oracle is installed on the server. If not, you will get "No valid Java version found: Please install Oracle JRE 1.8". Just follow the instructions and rerun `apt-get install imeji`

# Installation on other platforms
upcoming...

