## Admin Interface

![](https://github.com/nextcloud/nextant/blob/master/screenshots/admin.jpg)

***
### Settings
- **Nextant Version** : The version of installed _Nextant_.
- **Address of your Solr Servlet** : The address to reach your _Solr Servlet_.
- **Core** : The core to use to index your documents.
- **Timeout** : The length of time, in seconds, until request to _Solr_ times out.

Clicking on '**Test and Save**' will initiate a bunch of tests and checks on your _Solr_. If all tests returns valid, then your current configuration will be saved.

_Setting up **Nextant** so it connect to **Solr** is not enough to make it work. Please note that **Nextant** will not be enable until its first index._

***
### Indexing Files
- **Maximum File Size** : Files bigger than this will not be indexed.
- **Index Files Tree** : When searching, _Nextant_ not only use the content of your documents, but also their path and filename. Enabling this option will make every file of your cloud to have its path and name indexed even if _Nextant_ can't extract its content.
- **Disable default search from Files** : Once you enabled the **Index Files Tree** option, you can decide to not show the search results from _Files_ and only display the results from _Nextant_.
- **Index Public Links** : This will add a search box to the Shared Link pages so that non-logged people (anonymous) are able to search within the publicly available documents.
- **Index Federated Shares** : Include files shared from other nextcloud (via [Federation](https://nextcloud.com/federation/)).
- **Index External Storages** : Include files from external storage ([dropbox, amazon, SMB, ...](https://nextcloud.com/features/#externalstorage)).
- **Index Encrypted Files** : Include encrypted files into the index ([Under conditions](https://help.nextcloud.com/t/nextant-regarding-encrypted-files/5422)).
- **Last index** : Last execution of a general index.

_Please note that **Nextant** will download remote files and create temporary files in order to index them. Temporary files are deleted after being indexed.

***
