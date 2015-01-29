# start_ckan.sh

    #!/bin/sh

    echo "Starting ckan/postgresql"
    docker run -d --name db ckan/postgresql
    echo "Starting ckan/solr"
    docker run -d --name solr ckan/solr
    # docker run -d -p 80:80 --link db:db --link solr:solr ckan/ckan
    # docker run -d -p 80:80 --link db:db --link solr:solr cygri/ckan:2.2.1
    sleep 30
    echo "Starting cygri/ckan:2.2.1"
    docker run -i -t --link db:db --link solr:solr cygri/ckan:2.2.1 /sbin/my_init -- /bin/bash -c '$CKAN_HOME/bin/paster --plugin=ckan sysadmin -c $CKAN_CONFIG/ckan.ini add admin'
