# Getting started

Juju is a application modelling platform from Canonical and will allow users to deploy services onto Cloud based services or bare metal using platforms like Metal As A Service (MAAS). The client will run on most mainstream Linux OS either natively or using the Snap based client. The applications themselves will run on the operating system the charm has been compiled for, in our case this is currently Ubuntu Trusty or Ubuntu Xenial.

The simplest way to deploy Sparkler currently is by using the available bundles. Bundles are a collection of applications that provide a rough reference architecture. Once deployed you could then add more units, connect to different software or more.

https://youtu.be/akpiHie0QEs

# Deploying with Single Solr

    juju deploy cs:~spiculecharms/sparkler-basic
    juju run --unit solr/0 "wget https://dl.dropboxusercontent.com/u/8503756/crawldb.tgz -O /tmp/crawldb.tgz"
    juju run --unit solr/0 "tar xvfz /tmp/crawldb.tgz -C /opt/solr/server/solr/"
    juju run --unit solr/0 "chown -R solr:solr /opt/solr/server/solr/crawldb"
    juju run --unit solr/0 "su solr -c '/opt/solr/bin/solr restart'"
    juju expose solr

This will give you the very basic deployment a single solr unit and a single sparkler unit.

![gui](https://dl.dropboxusercontent.com/u/8503756/sparkler-solr.png)

    juju deploy cs:~spiculecharms/sparkler-basic-spark

This will give you a single solr unit but also a spark unit to run your crawls against instead of using the internal spark instance.

![gui2](https://dl.dropboxusercontent.com/u/8503756/sbs.png)

    juju deploy cs:~spiculecharms/sparkler-basic-spark
    juju run --unit solr/0 "wget https://dl.dropboxusercontent.com/u/8503756/crawldb.tgz -O /tmp/crawldb.tgz"
    juju run --unit solr/0 "tar xvfz /tmp/crawldb.tgz -C /opt/solr/server/solr/"
    juju run --unit solr/0 "chown -R solr:solr /opt/solr/server/solr/crawldb"
    juju run --unit solr/0 "su solr -c '/opt/solr/bin/solr restart'"
    juju expose solr
    juju expose spark

# Deploying with Solr Cloud

juju deploy cs:~spiculecharms/sparkler-scalable
juju deploy cs:~spiculecharms/sparkler-scalable-spark

# Using Sparkler

We have a number of juju actions written to automate the process:

    juju run-action sparkler/0 addseedurls urls=http://canonical.com,http://nasa.gov
    juju run-action sparkler/0 inject
    juju show-action-output ...
    juju run-action sparkler/0 crawl jobid=

# Scaling 

## Adding new Spark units

    juju add-unit -n X spark

where X is the number of new servers you want in addition to what you already have in your Spark cluster.

