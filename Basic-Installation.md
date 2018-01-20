# Installation of FullTextSearch with ElasticSearch and a Files Indexer

## Installation of Nextcloud App
- Installation of FullTextSearch : you can install the app directly from the appstore, or manually with the source from github.
- [Installation of FullTextSearch _ElasticSearch](https://github.com/nextcloud/fulltextsearch_elasticsearch/wiki)
- [Installation of Files_FullTextSearch ](https://github.com/nextcloud/files_fulltextsearch/wiki)

## Installation of ElasticSearch + "Ingest Attachment Plugin" on your server
First visit the ElasticSearch documentation:
https://www.elastic.co/guide/en/beats/libbeat/current/elasticsearch-installation.html

After you installed ElasticSearch as described, you have to install the requirements:
https://www.elastic.co/guide/en/elasticsearch/plugins/current/ingest-attachment.html

# Configuration

The configuration regarding all app you just installed can be done from the Admin Settings page, in the **Full text search** tab:

![](https://raw.githubusercontent.com/nextcloud/fulltextsearch/master/screenshots/configuration.png)



# First index

Run the command:

>     sudo -u www-data php ./occ fulltextsearch:index


[A complete list of the commands](/nextcloud/fulltextsearch/wiki/Commands)

