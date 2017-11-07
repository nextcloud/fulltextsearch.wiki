Welcome into Nextant Wiki!

_Nextant_ is a gateway between your _Nextcloud_ and a _Solr servlet_. Meaning that you need both installed to enable a full-text search on your files.

***
### _Installing the Solr servlet_

- [Quick guide on setting up a local standalone Solr.](/nextcloud/nextant/wiki/Setup-your-local-standalone-Solr) (small organization)

- [**Adviced**] [How to install Solr as a Service.](/nextcloud/nextant/wiki/Setup-your-local-Solr-as-a-Service)
(small and medium organization)

- [Install Solr as a SolrCloud](https://cwiki.apache.org/confluence/display/solr/SolrCloud) (big organization)

Please note that Apache Solr 7.x is not supported by Nextant and will never be.

***
### _Installing Nextant_

Installation of _Nextant_ can be done using the _Apps page_ (You will find it in the _Tools_ category) or manually:
- [Download the .zip from the appstore](https://apps.nextcloud.com/apps/nextant), unzip and place the **nextant/** folder in your nextcloud/apps/ (or clone the github and build the app yourself)
- Enable the app: **./occ app:enable nextant** or enable it using the _Apps_ page.

### _First step_

Once _Nextant_ is installed, you should be able to edit its settings from the administration page of your cloud and set the address/core of your _Solr_. 

After the setup complete, you will need to initiate the first indexing of your files:

      $ ./occ nextant:index 

When this is done, you have enabled a full-text search within your own files and shared document of your cloud.

***
More documentations about nextant:

- [Post-install reading](/nextcloud/nextant/wiki/Extracting,-Live-Update) _(**important**)_

- [List of error code](/nextcloud/nextant/wiki/Error-Code)

