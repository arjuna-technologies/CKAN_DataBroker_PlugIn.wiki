# Starting CKAN from Docker images

start_ckan.sh

    #!/bin/sh
  
    echo "Starting ckan/postgresql"
    docker run -d --name db ckan/postgresql

    echo "Starting ckan/solr"
    docker run -d --name solr ckan/solr
    sleep 30

    echo "Adding user 'admin'"
    # docker run -i -t --link db:db --link solr:solr ckan/ckan /sbin/my_init -- /bin/bash -c '$CKAN_HOME/bin/paster --plugin=ckan sysadmin -c $CKAN_CONFIG/ckan.ini add admin'
    docker run -i -t --link db:db --link solr:solr cygri/ckan:2.2.1 /sbin/my_init -- /bin/bash -c '$CKAN_HOME/bin/paster --plugin=ckan sysadmin -c $CKAN_CONFIG/ckan.ini add admin'
    sleep 10

    echo "Starting cygri/ckan:2.2.1"
    # docker run -d -p 80:80 --link db:db --link solr:solr ckan/ckan
    docker run -d -p 80:80 --link db:db --link solr:solr cygri/ckan:2.2.1

After "Adding user 'admin'" is printed you will be asked if an 'admin' account should be added, pass 'y'.
When prompted enter a password, then when prompted confirm the password.

The CKAN server will respond to http requests on port 80.

# Installing the CKAN DISQUS Plugin
Based on instructions from <https://github.com/ckan/ckanext-disqus>.

Log into your CKAN docker container

    docker exec -i -t <container_id> bash

Install the plugin

    pip install -e git+https://github.com/okfn/ckanext-disqus#egg=ckanext-disqus

Configure the plugin.  Edit the ckan.ini file (/etc/ckan/default/ckan.ini) in my installation.  Add/Edit the following

    ckan.plugins = disqus \<other-plugins\>
    disqus.name = YOUR_DISQUS_NAME #for our tests we own the nclckantest 'board'

Optionally bundle your docker container into a new image.


