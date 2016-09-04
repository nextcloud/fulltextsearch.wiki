# How to install your Standalone Solr and make it compatible with Nextant. 

There is different ways to use **Solr** and the simplest/fastest way is the standalone.

To keep this guide simple, we are assuming that the **Solr** will run on the same server than your **Nextcloud** and that you are the only user from that server. No remote request will be accepted by the **Solr** servlet, but no authentication plugins will be installed neither. Meaning, anyone that have access to the server will be able to add/delete/retrieve data from the **Solr**.

If you feel like you need to add some authentication, you can [have a look here](https://cwiki.apache.org/confluence/display/solr/Authentication+and+Authorization+Plugins) after this setup is done.

***
Assuming you already have java installed.

>     $ java -version
>     java version "1.8.0_101"
>     Java(TM) SE Runtime Environment (build 1.8.0_101-b13)
>     Java HotSpot(TM) 64-Bit Server VM (build 25.101-b13, mixed mode)


Create a specific folder, [download the last version of Apache Solr](https://lucene.apache.org/solr/) and untar/unzip it there. 

>     $ mkdir -p /path/to/solr
>     $ cd /path/to/solr
>     $ wget http://mirrors.ircam.fr/pub/apache/lucene/solr/6.2.0/solr-6.2.0.tgz
>     $ tar -zxvf solr-6.2.0.tgz
>     $ cd solr-6.2.0/server/

By default, **Solr** will listen onto every host of your server. You can specify to only use **127.0.0.1** (localhost) by 
editing **etc/jetty-http.xml** and modify this line _\(around line number 36\)_

    <Set name="host"><Property name="jetty.host" /></Set>

to

    <Set name="host"><Property name="jetty.host" default="127.0.0.1" /></Set>


Now, generate the configuration of the core that **Nextant** will use to store and search its data. We will use a basic configset.

>     $ cd solr/
>     $ cp -fr configsets/basic_configs nextant

edit the file **nextant/conf/managed-schema** and add this line at the end of it _\(before \</schema>\)_ :

    <field name="nextant_owner" type="text_general" indexed="true" stored="true"/>

Looks like we're done here; go back to /path/to/solr/solr-6.2.0/ and start the **Solr** servlet

>     $ cd ../..
>     $ bin/solr start

Wait for it to start (30 secondes) and create the core:

>     $ bin/solr create -c nextant

You will now stop and start **Solr** using _./solr stop_ and _./solr start_ from the /path/to/solr/solr-6.2.0/bin/ directory. 


***
Optionnaly, you will need a remote access to the webadmin of your Solr; and you might want it to be behind some kind of authentication. We will generate a htpasswd file to store your login and password:

>     $ sudo htpasswd -c /etc/apache2/htpasswd-solr admin

And use **mod_proxy** to display the webadmin at the same address than your Nextcloud like _https://your.cloud/solr/_. So edit /etc/apache2/sites-enabled/your-current-cloud.conf and add this to your current configuration _\(inside the \<VirtualHost:> \</VirtualHost>\)_:

    # Solr
    ProxyPass /solr/ http://localhost:8983/solr/
    ProxyPassReverse /solr/ http://localhost:8983/solr/

    <Location /solr>
      AuthType Basic
      AuthName "solr"
      AuthUserFile /etc/apache2/htpasswd-solr
      Require valid-user
    </Location>


Voila!

You can now install and set up **Nextant** from your **Nextcloud** administration page.

***
## Install Solr as a service.


Note that you can also install Solr as a service using the script from the bin/ directory:_

>     $ sudo bin/install_solr_service.sh /path/to/solr/solr-6.2.0.tgz

**Warning:** The script will create a new user _\(solr\)_, add an init script in _/etc/init.d/_, extract the archive in _/opt/_ and use _/var/solr_ to store its config, core and cache files.

Meaning that you will need to recreate the core (plus add the **filters**) and modify the configuration file to limit the requests to the **localhost**.