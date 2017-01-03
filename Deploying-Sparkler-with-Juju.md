# Getting started

Juju is a application modelling platform from Canonical and will allow users to deploy services onto Cloud based services or bare metal using platforms like Metal As A Service (MAAS). The client will run on most mainstream Linux OS either natively or using the Snap based client. The applications themselves will run on the operating system the charm has been compiled for, in our case this is currently Ubuntu Trusty or Ubuntu Xenial.

The simplest way to deploy Sparkler currently is by using the available bundles. Bundles are a collection of applications that provide a rough reference architecture. Once deployed you could then add more units, connect to different software or more.

# Deploying with Single Solr

juju deploy cs:~spiculecharms/sparkler-basic

This will give you the very basic deployment a single solr unit and a single sparkler unit.

![gui](https://dl.dropboxusercontent.com/u/8503756/sparkler-solr.png)

juju deploy cs:~spiculecharms/sparkler-basic-spark

This will give you a single solr unit but also a spark unit to run your crawls against instead of using the internal spark instance.


# Deploying with Solr Cloud

juju deploy cs:~spiculecharms/sparkler-scalable
juju deploy cs:~spiculecharms/sparkler-scalable-spark

# Using Sparkler


# Scaling 

