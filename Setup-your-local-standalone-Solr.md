# How to install your Standalone Solr and make it compatible with Nextant. 

There is different ways to use **Solr** and the simplest/fastest way is the standalone.

To keep this guide simple, we are assuming that the **Solr** will run on the same server than your **Nextcloud** and that you are the only user from that server. No remote request will be accepted by the **Solr** servlet, but no authentication plugins will be installed neither. Meaning, anyone that have access to the server will be able to add/delete/retrieve data from the **Solr**.

If you feel like you need to add some authentication, you can [have a look here](https://cwiki.apache.org/confluence/display/solr/Authentication+and+Authorization+Plugins) after this setup is done.

***

Assuming you already have java installed (jdk8 required).

>     $ java -version
>     java version "1.8.0_101"
>     Java(TM) SE Runtime Environment (build 1.8.0_101-b13)
>     Java HotSpot(TM) 64-Bit Server VM (build 25.101-b13, mixed mode)


There are older versions of **Solr** available in the various Linux repos, but these versions are not recommended for use with **Nextant**. Instead, we'll use a newer version.

Create a specific folder, [download the last version of Apache Solr 6 branch](https://lucene.apache.org/solr/) and untar/unzip it there. 

Please note that Apache Solr 7.x is not supported by Nextant and will never be.

>     $ mkdir -p /path/to/solr
>     $ cd /path/to/solr
>     $ wget http://mirrors.ircam.fr/pub/apache/lucene/solr/6.6.0/solr-6.6.0.tgz
>     $ tar -zxvf solr-6.6.0.tgz
>     $ cd solr-6.6.0/server/

By default, **Solr** will listen onto every host of your server. You can specify to only use **127.0.0.1** (localhost) by 
editing **etc/jetty-http.xml** and modify this line _\(around line number 36\)_

    <Set name="host"><Property name="jetty.host" /></Set>

to

    <Set name="host"><Property name="jetty.host" default="127.0.0.1" /></Set>


Now, generate the configuration of the core that **Nextant** will use to store and search its data. We will use a basic configset.

>     $ cd solr/
>     $ cp -fr configsets/basic_configs nextant

_Note that the schema of your core will be configured by Nextant._
Looks like we're done here; go back to /path/to/solr/solr-6.6.0/ and start the **Solr** servlet

>     $ cd ../..
>     $ bin/solr start

Wait for it to start (30 secondes) and create the core:

>     $ bin/solr create -c nextant


***

You will now manually stop and start **Solr** using _./solr stop_ and _./solr start_ from the /path/to/solr/solr-6.6.0/bin/ directory.

To make the **Solr** servlet auto-start at boot and auto-stop at shutdown, we will use init.d.

Make a new script and add it to /etc/init.d:
>     $ nano /etc/init.d/solr

Copy/paste the following code into your new script. Make sure you replace **/path/to/solr** with your actual path to where you installed solr. It needs to be changed twice; once for start and once for stop.
>     #!/bin/sh
>     # kFreeBSD do not accept scripts as interpreters, using #!/bin/sh and sourcing.
>     if [ true != "$INIT_D_SCRIPT_SOURCED" ] ; then
>         set "$0" "$@"; INIT_D_SCRIPT_SOURCED=true . /lib/init/init-d-script
>     fi
>     ### BEGIN INIT INFO
>     # Provides:          solr
>     # Required-Start:    $remote_fs
>     # Required-Stop:     $remote_fs
>     # Default-Start:     2 3 4 5
>     # Default-Stop:      0 1 6
>     # Short-Description: Solr Search Server
>     # Description:       Solr Search Server for use with Nextant full-text serch for NextCloud.
>     ### END INIT INFO
>     
>     # Author: Foo Bar <foobar@baz.org>
>     #
>     # Please remove the "Author" lines above and replace them
>     # with your own name if you copy and modify this script.
>     
>     # -force is only required if running solr as root
>     # change /path/to/solr to your actual solr path
>     # example: /opt/solr/solr-6.6.0/bin/solr start -force
>     start() {
>     /path/to/solr/bin/solr start -force
>     }
>     
>     # change /path/to/solr to your actual solr path
>     # example: /opt/solr/solr-6.6.0/bin/solr stop
>     stop() {
>     /path/to/solr/bin/solr stop
>     }
>     case "$1" in
>     start)
>     start
>     ;;
>     stop)
>     stop
>     ;;
>     
>     *)
>     echo $"Usage: $0 {start|stop}"
>     RETVAL=1
>     esac
>     exit 0

Save and exit that file (ctrl+O and ctrl+X in nano).

Make the file executable:
>     chmod +x /etc/init.d/solr

Now, we let rc.d build the symlinks for us:
>     update-rc.d solr defaults

### For systemd
```bash
# Create systemd file
cat > /etc/systemd/system/solr.service <<EOF
[Unit]
Description=Apache Solr for Nextcloud's nextant app fulltext indexing
After=syslog.target network.target remote-fs.target nss-lookup.target systemd-journald-dev-log.socket
Before=nginx.service

[Service]
Type=forking
WorkingDirectory=/path/to/solr/server
ExecStart=/path/to/solr/bin/solr start -force
ExecStop=/path/to/solr/bin/solr stop
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

# Enable the service
systemctl daemon-reload
systemctl enable solr
```

Done! Solr server should now auto-start at system startup, and will auto-shutdown at system shutdown.


***

Optionally, you will need a remote access to the webadmin of your Solr; and you might want it to be behind some kind of authentication. We will generate a htpasswd file to store your login and password:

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

