# Start Sparkler with Elasticsearch
Please have docker-compose installed on the local machine. Instructions can be found [here.](https://docs.docker.com/compose/install/)

Start the Network with containers for Sparkler, Elasticsearch, Kibana:
Note: The Sparkler container will not include Solr as the backend is Elasticsearch.

<pre>
cd sparkler-core/sparkler-deployment/docker/elasticsearch
# Build the sparkler image
python dockler.py --build
# Start the network with three containers (Sparkler, Elasticsearch, Kibana)
python dockler.py --run

# Use the following command to open the Sparkler container in your shell
python dockler.py --login
</pre>