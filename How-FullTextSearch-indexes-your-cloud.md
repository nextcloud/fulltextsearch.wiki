### During an index from the command line

1. For each _content provider_ from your setup and for each user, **FullTextSearch** will ask the _content provider_ for a list of documents (**Model/IndexDocument[]**) that belongs to the current user. The object **IndexDocument** will only contains minimal/enough information about the document like its **Id** (so the list of document takes minimum memory)

2. **FullTextSearch** gets the list of known **Model/Index[]** from database and compare their status with the list of documents returned by the _content provider_. A new list will be created containing only documents that are not in the database or documents which the date of the last index is anterior to the date of last modification.

3. **FullTextSearch** picks the first **Model/IndexDocument** from the list, and assign its relative **Model/Index**

4. The _content provider_ fill the **Model/IndexDocument** with more data, like the **Title**, **Access Rights** and of course the **Content** to be indexed. Some data specific to the _content provider_ can also be saved.

5. **FullTextSearch** now sends the fully completed **Model/IndexDocument** to the _search platform_ for indexing.

6. The _search platform_ will try to index the **Model/IndexDocument** and update the status of **Model/Index**.

7. **FullTextSearch** update the status of the **Index** in database, destroy the current **Model/IndexDocument** (to free memory) and will process to the next **Model/IndexDocument** in the list.  
**FullTextSearch** will return to **step #3** until there is no more **Model/IndexDocument** in the list.



![./occ fulltextsearch:test](https://raw.githubusercontent.com/nextcloud/fulltextsearch/master/screenshots/SchemaIndexCommand.jpg)




### From the cron, or the :live command

![./occ fulltextsearch:test](https://raw.githubusercontent.com/nextcloud/fulltextsearch/master/screenshots/SchemaIndexLive.jpg)



### When a search request occurs

![./occ fulltextsearch:test](https://raw.githubusercontent.com/nextcloud/fulltextsearch/master/screenshots/SchemaSearch.jpg)

