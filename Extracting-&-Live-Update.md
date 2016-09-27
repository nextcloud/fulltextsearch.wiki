### _What you need to know now that you've installed Nextant_

The installation and configuration of _Nextant_ is not over until you run a first indexing:

     $ ./occ nextant:index

_Note: Without that first indexing, no background jobs will be initiated but you can force it to be run as a background job:_

     $ ./occ nextant:index --background --force



***
Indexing is splited in 2 parts, the extraction that indexes the file content
and the update of the sharing rights to include (or exclude) documents to the search

This can be done using the _nextant:index_ command but a background process checks every few hours if a new indexing needs to be run. However, you have access to few options:

- **'Live Extract'** enables the extraction of its content as soon as the file is uploaded to the cloud,
- **'Live Document Update'** enables the update of sharing rights on the fly.





