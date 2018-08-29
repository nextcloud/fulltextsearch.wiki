### During an index from the command line

- For each _content provider_ from your setup and for each user, **FullTextSearch** will ask the _content provider_ for a list of documents (**Model/IndexDocument[]**) that belongs to the current user. The object **IndexDocument** will only contains minimal/enough information about the document like its **Id** (so the list of document takes minimum memory)

- **FullTextSearch** will get the list of known index from database and compare their status with the list of documents returned by the _content provider_.  
If a document is not in the database or if the date of its last index is anterior to the date of last modification, it will be send back to the _content provider_.

- The _content provider_ will fill the **Model/IndexDocument** with more data, like the **Title**, **Access Rights** and of course the **Content** to be indexed. Some data specific to the _content provider_ can also be saved.

- **FullTextSearch** now send the fully completed **Model/IndexDocument** to the _search platform_ for indexing.

- The _search platform_ will try to index the **Model/IndexDocument** and update the status of **Index**.

- **FullTextSearch** update the status of the **Index** in database, destroy the current **Model/IndexDocument** and will process to the next **Model/IndexDocument** in the list.


![./occ fulltextsearch:test](https://raw.githubusercontent.com/nextcloud/fulltextsearch/master/screenshots/SchemaIndexCommand.jpg)




### From the cron, or the :live command

![./occ fulltextsearch:test](https://raw.githubusercontent.com/nextcloud/fulltextsearch/master/screenshots/SchemaIndexLive.jpg)



### When a search request occurs

![./occ fulltextsearch:test](https://raw.githubusercontent.com/nextcloud/fulltextsearch/master/screenshots/SchemaSearch.jpg)

