### Purpose
 to allow index and provide search results for the multi-node and/or round-robin deployment of nextcloud, in this example using docker, docker-compose with possible swarm adaptation (compose file tune up)

### Scope 
allow indexing and search for multi-node deployment
* database: galera cluster, with mariadb
* files: glusterfs, local or same server bricks with native fuse mount, possible NFS mount (via gluster ganesha NFS export)
* network: docker bridge virtual network for services cluster.

notes:
* elastic docker yml has production settings
* for production system settings see [elastic](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html)
* kibana is optional
* to install [docker](https://docs.docker.com/install/#updates-and-patches) and [docker-compose](https://docs.docker.com/compose/install/)
* for most os docker `curl -sSL https://get.docker.com/ | CHANNEL=stable sh`
* for most os docker-compose

       curl -L https://github.com/docker/compose/releases/download/$(curl -Ls https://www.servercow.de/docker-compose/latest.php)/docker-compose-$(uname -s)-$(uname -m) > /usr/local/bin/docker-compose
       chmod +x /usr/local/bin/docker-compose
* Dockerfile is modified for [ingest-attachment](https://github.com/elastic/elasticsearch/tree/master/plugins/ingest-attachment) plugin to index inside certain file formats

***
In folder with docker-compose.yml on all nodes run `docker-compose up -d` to pull, build and start containers as daemons

You might want to setup each node to have full index for speed by injecting number_of_replicas in to cluster equal to cluster nodes - 1 (one of them is primary, not replica). Where ncfiles3 is Index name from Full text index Nextcloud admin settings:

     curl -XPUT 'localhost:9200/ncfiles3/_settings?pretty' -H 'Content-Type: application/json' -d'
     {
         "index" : {
             "number_of_replicas" : 4
         }
     }
     '

Access cluster status through kibana `http://localhost:45601/app/monitoring#/elasticsearch/indices/ncfiles3`

***
kibana view on index


`./docker-compose.yml`

        version: '2.1'
        services:
            elasticsearch:
              build: ./elasticsearch
              container_name: nces
              restart: always
              depends_on:
                mysqldb:
                  condition: service_healthy
              environment:
                 - cluster.name=ncsearch
                 - bootstrap.memory_lock=true
                 - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
                 # vmX host returns external IPs of other nodes from local DNS
                 # (specified as 172.22.1.254 for local Docker network, 
                 # might be any controlled DNS server or hosts file) 
                 - "discovery.zen.ping.unicast.hosts=vm1,vm2,vm3,vm4,vm5" 
                 - "network.host=0.0.0.0"
                 - "transport.host=0.0.0.0"
                 - "transport.bind_host=0.0.0.0"
                 # me.public returned as current node external IP you want cluster
                 # to communicate through, might be possible to use hosts file
                 - "transport.publish_host=me.public" 
                 - "xpack.security.enabled=false"
                 - "transport.tcp.compress=true"
              ulimits:
                memlock:
                  soft: -1
                  hard: -1
              # location for persistent data, in this case local SSD maount for speed
              volumes:
                - ../localssd/elasticsearch:/usr/share/elasticsearch/data
              ports: # in case you have nextcloud outside this docker network
                - 9300:9300
                - 9200:9200
              expose:  # in case you have nextcloud inside this docker network
                 - "9200"
                 - "9300"
              dns:
                - 172.22.1.254
              networks:
                cluster-network:
                  ipv4_address: 172.22.1.224
                  aliases:
                    - elasticsearch
    
        # just a web interface to monitor status
        kibana:
          image: docker.elastic.co/kibana/kibana:6.1.1
          container_name: kibana
          restart: always
          depends_on:
             - elasticsearch
          environment:
            ELASTICSEARCH_URL: http://172.22.1.224:9200
          ports:
            - 5601:5601
          dns:
            - 172.22.1.254
          networks:
            cluster-network:
              ipv4_address: 172.22.1.223
              aliases:
                - kibana
    
    networks:
      cluster-network:
        driver: bridge
        enable_ipv6: true
        ipam:
          driver: default
          config:
            - subnet: 172.22.1.0/24
            - subnet: fd4d:6169:6c63:6f77::/64

`./elasticsearch/Dockerfile`

     FROM docker.elastic.co/elasticsearch/elasticsearch:6.1.1
     RUN /usr/share/elasticsearch/bin/elasticsearch-plugin install --batch ingest-attachment


![kibana view of cluster](https://preview.ibb.co/kBw88b/Selection_013.png)