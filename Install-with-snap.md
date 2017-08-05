If you run Ubuntu, Fedora, Arch or a few other Linux distributions you can install sparkler via snapcraft/snaps.

If you run Ubuntu Xenial or later you can do this straight away, if you run another distro you'll need to install snapcraft: https://snapcraft.io/docs/core/install

    sudo snap install sparkler --devmode --beta

This will install sparkler, solr and the banana dashboard all ready to go. You then just run:

    sudo sparkler.inject -su "http://tika.apache.org"
    sparkler.crawl -id sjob-1501893028222  -m local[*] -i 1

(after the initial run with sudo, it isn't required on future runs.)

To view the output you can find solr at http://localhost:8983/solr and the dashboard at http://localhost:8983/banana