### ./occ nextant:check

This command is mainly used to check the stability of Nextant and Solr. Started without parameters, the command will only check the schema of the Solr Core.

>      --fix
Fix all conflicts in the schema of the Solr Core found using the command with no option.

>      --disable
Disable Nextant. 
When disabled using this command, the only way to re-enable Nextant is to start a new index.

>      --info / --infoall
Display information about Nextant and its current configuration (perfect when reporting an issue). 
**--infoall** will give slightly more information but will return sensitive data about your cloud.



***
### ./occ nextant:clear

Will clear your index. Doing so, no file will be indexed and Nextant will be disabled.

When disabled using this command, the only way to re-enable Nextant is to start a new index.



***
### ./occ nextant:index

The main command of Nextant which will index your files, based on your settings.

>     --force
This option will make Nextant to index and extract again all your files. This command should be run if you [edit the resource level to **Higher Performance** or **Lower Performance**](https://github.com/nextcloud/nextant/wiki/Admin-Interface#nextant-status)

>     --user USER
This way, the command will only index the documents from this user.

>     --background
Nextant will start a new index operation on the next tick of your cron.

>     --unlock
When running using the command line or as a background process, Nextant will lock Solr so it does not start parallel index operations. In case anything bad happen while indexing, your Solr might be locked for up to 15 minutes but you can choose to unlock Solr with this option. Beware that if your Solr is locked, it can also means that another process is actively indexing.

>     --background --unlock
you can bypass the first index from the command line and force it to be run as a background process on the next tick of your cron.

>     --bookmarks
Index/Update bookmarks.

>     --files / --files_extract / --files_update
Index/Extract/Update files.


***
### ./occ nextant:live

It is adviced to run this command in a [screen](https://www.gnu.org/software/screen/).

The command will run until human interruption (using _Ctrl-C_) and will **instantly** update your index on any modification of your filesystems.


***
### ./occ nextant:optimize

This command will **optimize** your index by merging its segments. You will need to use this command if your searches start to take too much time. Beware that your index will not be accessible while optimizing and the process can take up to few hours.

>      --commit
Will commit pending changes to the index.

***
### ./occ nextant:pick document_id

Display data from the index regarding the document_id.
To get the ID of a file, display its details (right panel) and click on the icon to display the local link. The number at the end of the shown address if your file ID.

>      --search keyword
You can search a keyword in the selected document.