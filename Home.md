**Full text search** is the core App of a full-text search framework for your Nextcloud. 
To have it operate, and get content indexed, some other Apps are needed: 

- Some **Providers Apps** to extract content from your Nextcloud. 
- A **Platform App** that communicate with a search platform _(ie. Elastic Search, Solr, ...)_ in order to index the content provided by the **Providers**.   
_Note: There is no limit to the number of Platform-App to be installed, however only one can be selected from the Admin Interface_


### List of Providers Apps:

- [Files_FullTextSearch](https://github.com/nextcloud/files_fulltextsearch) - Index your files.



### List of Platform Apps:

- [FullTextSearch_ElasticSearch](https://github.com/nextcloud/fulltextsearch_elasticsearch) - Use Elasticsearch to index content.
- [FullTextSearch_SQL](https://github.com/jplitza/fulltextsearch_sql) - Use the Nextcloud database to index content.




# Documentations

- [Basic Installation to index your files in Elasticsearch](/nextcloud/fulltextsearch/wiki/Basic-Installation)
