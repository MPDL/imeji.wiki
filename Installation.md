# imeji 4.4 - Manual Installation
## Requirements
* Installed Java 11 or newer, e.g. [Oracle OpenJDK](https://jdk.java.net/) or [AdoptOpenJDK](https://adoptopenjdk.net/)
* Installed [Apache Tomcat 9](https://tomcat.apache.org/download-90.cgi)
* Installed [Elasticsearch 6.5.4](https://www.elastic.co/downloads/past-releases/elasticsearch-6-5-4)
* Current release of [imeji.war](http://rd.mpdl.mpg.de/nexus/service/local/artifact/maven/content?r=releases&g=org.imeji&a=imeji&p=war&v=RELEASE). 
(Older releases can be found in the [archive](http://rd.mpdl.mpg.de/nexus/#nexus-search;quick~imeji).)
* Current [imeji.properties file](https://raw.githubusercontent.com/MPDL/imeji/master/src/main/resources/imeji.properties)


## Configuration
* Rename `imeji-x.x.x.war` to `imeji.war` and put it into Tomcat's `webapp` directory
* Put `imeji.properties` into Tomcat's `conf` directory
* Edit `imeji.properties`:
  * **imeji.instance.url** Set to the URL on which imeji will run
  * **elastic.url** Set to the URL on which your elasticsearch REST interface runs (http://localhost:9200 for default installations)
  * **imeji.tdb.path** Set to a writeable directory where imeji can store its database (Apache Jena)
  * **imeji.storage.path** Set to a writeable directory where imeji can store the binary files


* Add a file `vocabulary.properties` to the Tomcat's conf directory. It can be empty or contain links to interfaces of external vocabulary APIs, e.g. MPDL's CoNE service:
```
google_geo_api=https://maps.googleapis.com/maps/api/geocode/json?sensor=false&address=
cone_CreativeCommons_licenses=http://api.creativecommons.org/rest/1.5/simple/chooser?locale=
cone_authors=http://pubman.mpdl.mpg.de/cone/persons/query?format=json&n=10&m=full&q=
cone_journals=http://pubman.mpdl.mpg.de/cone/journals/query?format=json&n=10&m=full&q=
cone_Languages_(iso639-3)=http://pubman.mpdl.mpg.de/cone/iso639-3/query?format=json&n=10&m=full&q=
cone_IANA_Mimetypes=http://pubman.mpdl.mpg.de/cone/mimetypes/query?format=json&n=10&m=full&q=
cone_DDC_Subjects=http://pubman.mpdl.mpg.de/cone/mpipks/query?format=json&n=10&m=full&q=

```
## Running imeji
* Startup Elasticsearch
* Startup Tomcat
* During the first startup, an admin user will be automatically created. The credentials can be found in the imeji.log file in Tomcat's log directory
```
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    
    CREATING NEW SYSADMIN
    Use this user to recover your system
    
    EMAIL: ***********@imeji.org
    PASSWORD: *****
    
    Created admin user successfully!
    
    PLEASE CHANGE USER AND PASSWORD IMMEDIATELY
    
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
```
  * Access imeji in browser, e.g. via http://localhost:8080/imeji for a local installation


# imeji 4.0 - imeji 4.3 - Manual Installation / Installation on other platforms

## Requirements
* Installed [Java SE 8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* Installed [Apache Tomcat 8](https://tomcat.apache.org/download-80.cgi)
* Installed [Elasticsearch 2.3.2](https://www.elastic.co/de/downloads/past-releases/elasticsearch-2-3-2) with activated [ICU Analysis plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/current/analysis-icu.html)
* Release 4.3.2 of [imeji.war](https://rd.mpdl.mpg.de/nexus/service/local/repositories/releases/content/org/imeji/imeji/4.3.2/imeji-4.3.2.war). 
(Older releases can be found in the [archive](http://rd.mpdl.mpg.de/nexus/#nexus-search;quick~imeji).)
* Current [imeji.properties file](https://raw.githubusercontent.com/MPDL/imeji/master/src/main/resources/imeji.properties)


## Configuration
* Rename `imeji-x.x.x.war` to `imeji.war` and put it into Tomcat's `webapp` directory
* Put `imeji.properties` into Tomcat's `conf` directory
* Edit `imeji.properties`:
  * **imeji.instance.url** Set to the URL on which imeji will run
  * **elastic.cluster.name** must be set to the same value as your **cluster.name** property in elasticsearch.yml configuration
  * **elastic.cluster.home** Set to a writeable directory where imeji will store its search index
  * **elastic.analyser** Set to _ducet_sort_ when ICU plugin is installed
  * **imeji.tdb.path** Set to a writeable directory where imeji can store its database
  * **imeji.storage.path** Set to a writeable directory where imeji can store the binary files


* Add a file `vocabulary.properties` to the Tomcat's conf directory. It can be empty or contain links to interfaces of external vocabulary APIs, e.g. MPDL's CoNE service:
```
google_geo_api=https://maps.googleapis.com/maps/api/geocode/json?sensor=false&address=
cone_CreativeCommons_licenses=http://api.creativecommons.org/rest/1.5/simple/chooser?locale=
cone_authors=http://pubman.mpdl.mpg.de/cone/persons/query?format=json&n=10&m=full&q=
cone_journals=http://pubman.mpdl.mpg.de/cone/journals/query?format=json&n=10&m=full&q=
cone_Languages_(iso639-3)=http://pubman.mpdl.mpg.de/cone/iso639-3/query?format=json&n=10&m=full&q=
cone_IANA_Mimetypes=http://pubman.mpdl.mpg.de/cone/mimetypes/query?format=json&n=10&m=full&q=
cone_DDC_Subjects=http://pubman.mpdl.mpg.de/cone/mpipks/query?format=json&n=10&m=full&q=

```
## Running imeji
* Startup Elasticsearch
* Startup Tomcat
* During the first startup, an admin user will be automatically created. The credentials can be found in the imeji.log file in Tomcat's log directory
```
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    
    CREATING NEW SYSADMIN
    Use this user to recover your system
    
    EMAIL: ***********@imeji.org
    PASSWORD: *****
    
    Created admin user successfully!
    
    PLEASE CHANGE USER AND PASSWORD IMMEDIATELY
    
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
```
  * Access imeji in browser, e.g. via http://localhost:8080/imeji for a local installation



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
