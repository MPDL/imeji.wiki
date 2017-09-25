# Installation for Debian Server

_Supported Debian version: 8 (Jessie)_

**Add MPDL repository**

    wget -qO - http://repository.mpdl.mpg.de/MPDL.gpg.key | apt-key add -
    echo "deb http://repository.mpdl.mpg.de/ Jessie main" >> /etc/apt/sources.list.d/mpdl-repo.list

**Install imeji**

    apt-get update
    apt-get install imeji

__Note:__ imeji will check if Java 1.8 from Oracle is installed on the server. If not, you will get "No valid Java version found: Please install Oracle JRE 1.8". Just follow the instructions and rerun `apt-get install imeji`

# Installation on other platforms
upcoming...

