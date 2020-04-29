This page contains the release-checklists for imeji. <br>
Each checklist consists of all things that are necessary and crucial for the delivery of the actual release version.

# Release checklists
## imeji 4.9
* No actions required

## imeji 4.8
* Upgrade Elasticsearch to version 7.5.2

## imeji 4.7
* Reindex is required as there's a new field in the folders mapping (info.splitted - used for Collection metadata field of type "Keywords")
* If an own "list of Organizations" was already defined set the "Enable suggestion for Organizations" option to "Separate list of organizations" to activate the list of organizations (#1157)
Admin > Configuration > Automatic suggestion > Enable suggestion for Organizations > Separate list of organizations

## imeji 4.6
* Elasticsearch: Compeletely delete indexes (e.g. by removing data directory of elasticsearch) and reindex during startup (by setting REINDEX=true in startup.properties)
* New css required (imeji-sass project), if no internal css is used
* You need to update Jena database. In order to do so: 
  Copy file src/main/resources/migration/addTimestampToUserGroups to imeji/tdb/ (location of Jena database files).
  Rename copied file to 'migration.txt'.
  Start server.
  Remove 'migration.txt' file after server start up.
  See also src/main/resources/migration/README.txt.

## imeji 4.5
* Elasticsearch 7 required
* Do a re-index after system start

## imeji 4.4
* Tomcat 9 required
* Elasticsearch 6.5 required
* New property in imeji.properties: elastic.url=http://localhost:9200
  * All other elastic properties can be removed
* Do a re-index after system start.

## imeji 4.3
* Delivery of the css files (#954)
* Do a re-index after system start. (#960, #963)
  Admin > Tools > Search > RE-INDEX 
* Recalculate web images and thumbnails. (#833) 
  Admin > Tools > Recalculate web image and thumbnail 
* Activate the "configure email content" option. (#1048)
  Admin > Tools > Set email content editable / reset edited content > "EMAIL CONTENT"