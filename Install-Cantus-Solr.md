## Local install
For local dev, just run Jetty.

## Tomcat install (WIP)
1. Install `tomcat7` (through `brew` if on OSX or `apt-get` on Ubuntu).
2. In `/cantus/public/solr/` run `sudo sh rebuild-solr-osx.sh` if on OSX or `sudo sh rebuild-solr-linux.sh` if on Linux.
3. `cd` into your Tomcat `webapps` directory.  The location of this directory varies depending on your system configuration and how you chose to install Tomcat.  On my system (with Tomcat 7 installed via Brew on OSX), this directory is `/usr/local/Cellar/tomcat/7.0.54/libexec/webapps/`.
4. Within this `webapps` directory, create a symbolic link that points to the Solr `.war` file that you generated in step 2.  This symbolic link should be called `cantusdata-solr.war` and point to `/cantus/public/solr/target/cantusdata-solr.war`.
5. Install config file ???