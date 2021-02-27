# Elasticsearch
Please have docker-compose installed on the local machine.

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

## Dev Container
A single container with Sparkler & Solr, and the build tools can be created with the following commands:
<pre>
cd sparkler-core/sparkler-deployment/docker
# Build the sparkler image
python dockler.dev.py --build
# Start a single container (with Sparkler + Solr)
python dockler.dev.py --run

# Use the following command to open the Sparkler container in your shell
python dockler.dev.py --login
</pre>