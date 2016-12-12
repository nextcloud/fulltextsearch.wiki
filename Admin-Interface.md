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
This option will allow Nextant to index your users' files.

- **Maximum File Size** : Files bigger than this will not be indexed.
- **Index Files Tree** : When searching, _Nextant_ not only use the content of your documents, but also their path and filename. Enabling this option will make every file of your cloud to have its path and name indexed even if _Nextant_ can't extract its content.
- **Disable default search from Files** : Once you enabled the **Index Files Tree** option, you can decide to not show the search results from _Files_ and only display the results from _Nextant_.
- **Index Public Links** : This will add a search box to the Shared Link pages so that non-logged people (anonymous) are able to search within the publicly available documents.
- **Index Federated Shares** : Include files shared from other nextcloud (via [Federation](https://nextcloud.com/federation/)).
- **Index External Storages** : Include files from external storage ([dropbox, amazon, SMB, ...](https://nextcloud.com/features/#externalstorage)).
- **Index Encrypted Files** : Include encrypted files into the index ([Under conditions](https://help.nextcloud.com/t/nextant-regarding-encrypted-files/5422)).
- **Last index** : Last execution of a general index.

_Please note that **Nextant** will download remote files and create temporary files in order to index them. Temporary files are deleted after being indexed._

***
### Indexing Bookmarks
This option will allow Nextant to index the content of the documents linked in your users' bookmarks.

_Please note that **Nextant** will download remote documents and create temporary files in order to index them. Temporary files are deleted after being indexed._

***
### Nextant Status
- **Resource Level** : Define the resource level you wish to assign to Nextant during indexes and searches. 

The main difference of performance will be noticeable during the display of results. **Higher Performance** will display better highlights. **Lower Performance** will only displays the file names with no extracts at all.
When choosing **Higher Performance** or **Lower Performance** it is strongly adviced to re-index all your files using this command:

>     ./occ nextant:index --force

- **Live Index** : Select how you wish to enable [Live Index](https://github.com/nextcloud/nextant/wiki/Extracting,-Live-Update). Semaphore will require _sysvmsg_ enabled; usually, a single line to uncomment in your **php.ini** will do the trick.

- **Background Index Delay** : As explained in [here](https://github.com/nextcloud/nextant/wiki/Extracting,-Live-Update) you can modify the minimum delay to wait before starting a new general index.

- **Number of documents** : Number of documents indexed.

- **Number of segments** : Optimizing your index works like defrag : each time you update the index - _ie. creating/editing file, moving file, editing sharing rights, deleting files, ..._ - you are fragmenting your index into segments. If this number seems too high, you can run:

>     ./occ nextant:optimize

