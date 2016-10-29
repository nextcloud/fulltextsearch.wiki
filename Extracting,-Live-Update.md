### _What you need to know now that you've installed Nextant_

The installation and configuration of _Nextant_ is not over until you run a first indexing:

     $ ./occ nextant:index

_Note: Without that first indexing, no background jobs will be initiated but you can force it to be run as a background job:_

     $ ./occ nextant:index --background --unlock


***
Nextant indexes your documents in 4 differents ways:

Each tick of your crontab (15 minutes), nextant will check your configuration:
- If no indexes have been started within the last 24 hours, nextant will force a full scan+index on all your files.
- If _Live Index_ is not checked the app will scan all your files and index (or update) those who have been created/modified but only if any file has been created/modified/deleted (or its sharing right edited) and if the last index is older than 2 hours (by default ; configurable in the Admin UI).
- If _Live Index_ is checked, nextant will index/update only the files that have been created/modified within the last 15 minutes.

- If you want instant index/update without waiting for the next tick of your crontab, you will need to execute the **./occ nextant:live** command (in a screen).



***
Solr will needs memory when you start indexing/querying a descent number of documents, you can increase the allocated pool of memory (default is 512 MB):

- if Solr is installed as a service: by editing _/etc/default/solr.in.sh_
>      SOLR_HEAP="2048m"

- if Solr is installed as a standalone:
>      ./bin/solr start -m 2g

***
[Also, Nextant provide more features, that requiert some more configuration](https://github.com/nextcloud/nextant/wiki/And-some-more-...)


