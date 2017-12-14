# How to install your Solr servlet as a Service and make it compatible with Nextant. 

This installation is [more or less the same process than the simple Standalone](https://github.com/daita/nextant/wiki/Setup-your-local-standalone-Solr). The advantage of **Solr** as a service is that it launch itself after a reboot of the box. However, you will need a root access.

To keep this guide simple, we are assuming that the **Solr** will run on the same server than your **Nextcloud** and that you are the only user from that server. No remote request will be accepted by the **Solr** servlet, but no authentication plugins will be installed neither. Meaning, anyone that have access to the server will be able to add/delete/retrieve data from the **Solr**.

If you feel like you need to add some authentication, you can [have a look here](https://cwiki.apache.org/confluence/display/solr/Authentication+and+Authorization+Plugins) after this setup is done.

***
Assuming you already have java installed.

>     $ java -version
>     java version "1.8.0_101"
>     Java(TM) SE Runtime Environment (build 1.8.0_101-b13)
>     Java HotSpot(TM) 64-Bit Server VM (build 25.101-b13, mixed mode)


[download the last version of Apache Solr 6 branch](https://lucene.apache.org/solr/) and untar/unzip wherever your want. We will create a specific folder to keep stuff cleaner:

>     $ mkdir ~/solr_install/
>     $ cd ~/solr_install/
>     $ wget http://mirrors.ircam.fr/pub/apache/lucene/solr/6.6.2//solr-6.6.2.tgz
>     $ tar -zxvf solr-6.6.2.tgz

Please note that Apache Solr 7.x is not supported by Nextant and will never be.

We will start the installation process. _if you are already running solr (as a standalone, for example) you have to stop its process first._

>     $ sudo ./solr-6.6.2/bin/install_solr_service.sh solr-6.6.2.tgz

## Security

By default, **Solr** will listen onto every host of your server. There is two ways of fixing this; you can edit the configuration of your **Solr** or add some iptables rules. You can also do both. 

- Fixing through configuration: 

edit (as a root) **/opt/solr/server/etc/jetty-http.xml** and modify this line _\(around line number 36\)_:

     <Set name="host"><Property name="jetty.host" /></Set>

to

     <Set name="host"><Property name="jetty.host" default="127.0.0.1" /></Set>

_(Please note that setting SOLR_HOST in /etc/default/solr.in.sh is not effective)._

- Fixing through iptables rules:

>     $ sudo iptables -A INPUT -p tcp -s localhost --dport 8983 -j ACCEPT
>     $ sudo iptables -A INPUT -p tcp --dport 8983 -j DROP

use the init script to start the **Solr** servlet: 

>     $ sudo /etc/init.d/solr start


Now, generate the core that will be used by Nextant:

>     $ sudo -u solr /opt/solr/bin/solr create -c nextant

**You need to create the core using the user _\(default: solr\)_ created during the installation.** 
If you have an error like this: _ERROR: Error CREATEing SolrCore 'nextant': Unable to create core [nextant] Caused by: /var/solr/data/nextant/data_ you will need to delete your core using '_sudo /opt/solr/bin/solr delete -c nextant_' and try again to create your core.

**Looks like we're done here;** 



***
Optionnaly, you will need a remote access to the webadmin of your Solr; and you might want it to be behind some kind of authentication. We will generate a htpasswd file to store your login and password:

>     $ sudo htpasswd -c /etc/apache2/htpasswd-solr admin

And use **mod_proxy** and **mod_proxy_http** to display the webadmin at the same address than your Nextcloud like _https://your.cloud/solr/_. So edit /etc/apache2/sites-enabled/your-current-cloud.conf and add this to your current configuration _\(inside the \<VirtualHost:> \</VirtualHost>\)_:

    # Solr
    ProxyPass /solr/ http://localhost:8983/solr/
    ProxyPassReverse /solr/ http://localhost:8983/solr/

    <Location /solr/>
      AuthType Basic
      AuthName "solr"
      AuthUserFile /etc/apache2/htpasswd-solr
      Require valid-user
    </Location>


Voila!

You can now install and set up **Nextant** from your **Nextcloud** administration page.

