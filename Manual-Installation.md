* [Introduction](#Introduction)
* [Prerequisites](#Prerequisites)
* [Installing Prerequisites](#InstallPrereq)
    * [build-essential](#buildEssential)
    * [curl](#curl)
    * [xsltproc](#xsltproc)
    * [Apache](#Apache)
    * [Perl](#Perl)
    * [mod_perl2](#mod_perl2)
    * [libxml-namespacefactory-perl (for perl package XML:: )](#libxmlNsPerl)
    * [cwm](#cwm)
    * [Java](#Java)
    * [Git](#Git)
    * [Tomcat](#Tomcat)
    * [Sesame](#Sesame)
    * [Raptor and rdfdiff](#rdfdiff)
    * [RDF Shell](#RdfShell)
* [Download the RDF Pipeline Framework](#DownloadRDFPipelineFramework)
* [Configuration](#Configuration)
    * [Set Permissions](#SetPermissions)
    * [Enable Apache RDF Pipeline Framework Lookup](#ApacheConfigRdfPipeFrame)
    * [Specifying a master pipeline definition](#SpecMasterPipeDef)
* [Test your installation](#TestInstallation)
    * [sample-pipeline-FileNode](#SamplePipeFileNode)
    * [sample-pipeline-GraphNode](#SamplePipeGraphNode)
* [Red Hat / CentOS Notes](#RedHatCentosNotes)
* [Troubleshooting](#Troubleshooting)

<a name="Introduction"/>
# Introduction

This page describes the manual process of installing the RDF Pipeline Framework and other important components on which it depends.

<a name="Prerequisites"/>
# Prerequisites

* **Linux** - versions known to work:
    * Ubuntu 10.04 - This worked in the past, but has not been tested recently.
    * Ubuntu 12.04 

* **build-essential** - this includes a C compiler and other things that are needed for building some software packages.
* **Apache** - versions known to work:
    * 2.2.22 
* **Perl** - versions known to work:
    * 5.10.1 
* **mod_perl2** - versions known to work:
    * 2.000005 
* **libxml-namespacefactory-perl**

    Several perl modules The installation instructions below for the RDF Pipeline Framework include the installation of the necessary perl modules.
* **cwm**
* **curl**
* **xsltproc**
* **rapper** - from Dave Beckett's Raptor library (for tools/skolemize) 

If using GraphNode with Sesame:
* **Tomcat** - versions known to work:
    * 6.0.35-1ubuntu3.4
    * 7.0.28-4+deb7u1 
* **Sesame** - versions known to work:
    * 2.7.11 (tested on tomcat7) 

Determine linux version:
```
uname -a
```

<a name="InstallPrereq"/>
# Installing Prerequisites

<a name="buildEssential"/>
## build-essential
```
sudo apt-get update
sudo apt-get -y install build-essential
```

<a name="curl"/>
## curl
```
sudo apt-get update
sudo apt-get -y install curl
```

<a name="xsltproc"/>
## xsltproc
```
sudo apt-get update
sudo apt-get -y install xsltproc
```

<a name="Apache"/>
## Apache

See if apache2 is installed already, and check version:
```
curl -I http://localhost/
```

Install apache2:
```
sudo apt-get update
sudo apt-get -y install apache2
```

<a name="Perl"/>
## Perl

See if perl is installed already, and check version:
```
perl --version
```

Install perl:
```
sudo apt-get update
sudo apt-get -y install perl
$ cpan
cpan[3]> o conf make_install_make_command 'sudo /usr/bin/make'
cpan[4]> o conf mbuild_install_build_command 'sudo ./Build'
cpan[5]> o conf auto_commit 1
cpan[6]> o conf prerequisites_policy follow
cpan[7]> exit
# Check version:
perl --version
```
See http://learnperl.scratchcomputing.com/tutorials/configuration/#cpan_clients

<a name="mod_perl2"/>
## mod_perl2

See if mod_perl2 is already installed:
```
perl -Mmod_perl2 < /dev/null
```

Install mod_perl2:
```
sudo apt-get update
sudo apt-get -y install libapache2-mod-perl2
sudo service apache2 restart
# Check version (fails but indicates the current version):
perl -Mmod_perl2\ 999
```

<a name="libxmlNsPerl"/>
## libxml-namespacefactory-perl (for perl package XML::NamespaceFactory)

Apparent, perl package XML::NamespaceFactory must be installed via apt-get instead of cpan:
```
sudo apt-get update
sudo apt-get -y install libxml-namespacefactory-perl
```

<a name="cwm"/>
## cwm

Installation instructions: [http://www.w3.org/2000/10/swap/doc/CwmInstall]

```
sudo mkdir /opt/cwm
cd /opt/cwm
sudo wget http://www.w3.org/2000/10/swap/cwm.tar.gz
sudo tar xvzf cwm.tar.gz
cd cwm-1.2.1
sudo python setup.py install
```

Verify the installation and check the version:
```
cwm < /dev/null
#Processed by Id: cwm.py,v 1.197 2007/12/13 15:38:39 syosi Exp 
        #    using base file:///home/dbooth/rdf-pipeline/trunk/doc/
        
#  Notation3 generation by
#       notation3.py,v 1.200 2007/12/11 21:18:08 syosi Exp

#   Base was: file:///home/dbooth/rdf-pipeline/trunk/doc/
    
#ENDS
```

<a name="Java"/>
## Java

See if it is already installed:
```
java -version
```

If not installed: 
```
sudo apt-get update
sudo apt-get install default-jre
```

For additional installation guidance: [https://help.ubuntu.com/community/Java]

<a name="Git"/>
# Git

To install git: 

Verify whether git is installed or not: 
```
git -v
```

If it is not installed, it can be installed as follows: 
```
sudo apt-get update
sudo apt-get install git
```

<a name="Tomcat"/>
## Tomcat

TODO: Figure out instructions for RedHad/CentOS/Fedora systems. This link may help: [http://newpush.com/how-to-install-tomcat-6-on-rhel-6-or-centos-6/]

See if tomcat is already installed:
```
dpkg --list | grep tomcat
```

1. Install it:
    ```
    sudo apt-get update
    sudo apt-get -y install tomcat7 tomcat7-admin
    ```

2. Enable the tomcat manager. Edit /etc/tomcat7/tomcat-users.xml to the these lines just before the ending </tomcat-users> line (but change them to use a more secure password):
    ```
    <role rolename="manager-gui"/>
    <user username="tomcat" password="tomcat" roles="manager-gui"/>
    ```

3. Increase tomcat's java heap memory allocation. Edit /etc/default/tomcat7 to change the line that begins {{{JAVA_OPTS="-Djava.awt.headless=true}} to something like the following. In the example below, "-Xmx2g" means 2GB, but you can choose the amount you want to allocate. "-Xmx1024m" would mean 1024MB, or 1GB.
    ```
    JAVA_OPTS="-Djava.awt.headless=true -Xmx2g -XX:+UseConcMarkSweepGC"
    ```

4. Change ownership to enable tomcat applications to write:
    ```
    sudo chown -R tomcat7:tomcat7 /usr/share/tomcat7
    ```

5. Restart tomcat:
    ```
    sudo service tomcat7 restart
    ```

6. Verify that tomcat works by browsing to [http://localhost:8080/] . You should see an "It works !" message.

<a name="Sesame"/>
## Sesame

Sesame will use two components: the sesame server, which is a SPARQL RDF store used as the backend; and the openrdf-workbench, which is a browser-based frontend that provides a GUI for managing the sesame server and issuing interactive queries.

1. Download Sesame 2.6.2 by following download links from [http://www.openrdf.org/download_sesame2.jsp] to [http://sourceforge.net/projects/sesame/files/Sesame%202/] to [http://sourceforge.net/projects/sesame/files/latest/download?source=files]

1. Unpack:
    ```
    tar xzvf openrdf-sesame-2.7.11-sdk.tar.gz
    ```
    
    For some unknown reason, tar seems to give a warning:
    ```
    tar: A lone zero block at 174472
    ```

    but it does not seem to cause any harm.

2. Deploy the sesame and openrdf war files. As root:
    ```
    # cd to your unpacked sesame directory, which may be different from this:
    cd openrdf-sesame-2.7.11
    cd war
    sudo cp *.war /var/lib/tomcat7/webapps
    sudo service tomcat7 restart
    ```

3. After installation of both sesame and openrdf-workbench, open a browser and tell the workbench where the sesame server is. Assuming they are both installed on localhost:8080, browse to [http://localhost:8080/openrdf-workbench/repositories/NONE/server] and change the server to [http://localhost:8080/openrdf-sesame] (unless you deployed tomcat on a different port).

To test sesame, you will also need to create a repository, as described below in the section on testing.
<a name="rdfdiff"/>
## Raptor and rdfdiff

Raptor (by Dave Beckett) provides RDF parsers and an rdfdiff utility that is used by the RDF Pipeline regression test suite to compare RDF files.  To install:

1. Download the latest version of raptor from http://download.librdf.org/source/ into some directory, such as /downloads/raptor .
    ```
    mkdir /downloads/raptor
    cd /downloads/raptor
    wget 'http://download.librdf.org/source/raptor2-2.0.15.tar.gz'
    ````

2. Install it (substituting the appropriate directory instead of /downloads/raptor ):
    ```
    ./configure
    make
    make test
    sudo make install
    make installcheck
    ```

3. Add the utils directory to the PATH by following instructions in the <a href="https://github.com/rdf-pipeline/framework/wiki/Manual-Installation#ApacheConfigRdfPipeFrame">Apache configuration section</a>.

<a name="RdfShell"/>
## RDF Shell (POSSIBLY OBSOLETE SECTION -- SEE rdfdiff)

The <a href="https://github.com/seebi/rdf.sh">RDF shell</a> and the libraries on which it builds provides a helpful suite of tools for RDF development and testing.  To install: 

1. Download the package file rdf.sh_0.5_all.deb at https://github.com/seebi/rdf.sh/downloads
2. Install the package: 
    ```
    sudo dpkg -i /path/to/your/rdf.sh_X.Y_all.deb
    sudo apt-get -f install
    ```

    Note that the dpkg install may fail initially since some dependencies will be missing until the install brings them all in.  This will bring in roquet, and rapper.   The RDF shell author also recommends bringing in <a href="http://zsh.sourceforge.net/">zsh</a> for auto completion.

The <a href="http://librdf.org/">Redlands RDF framework</a> provides some other useful RDF libraries too.

<a name="DownloadRDFPipelineFramework"/>
# Download the RDF Pipeline Framework

1. Download the RDF Pipeline Framework project from github:
    ```
    cd $HOME
    git clone https://github.com/rdf-pipeline/framework.git rdf-pipeline
    ```

3. Download required Perl modules. This will dynamically determine the list of perl modules needed, and then download them:
    ```
    cd $HOME/rdf-pipeline/scripts
    ./get_perl_modules.sh
    ```

    This will take 10-20 minutes on a good network connection.


<a name="Configuration"/>
# Configuration

<a name="SetPermissions"/>
## Set permissions

Make the file and directory permission modifications to all your user account to run
tests and other pipeline software without file permission errors.

1. Add your user to www-data group
    ```
    sudo usermod -a -G www-data <your username>
    ```

2. set the  permissions for /var/www
    ```
    cd /var
    sudo chmod -R 4775 www 
    sudo chgrp www-data www
    sudo chown www-data www
    ```
    
3. clean up for a fresh directory
    ```
    sudo rm -rf /var/www/* 
    ```
    
4. set the umask for apache 
    ```
    sudo vi /etc/init.d/apache2
    Add this line: 
    umask 002
    save it
    sudo service apache2 restart
    ```

<a name="ApacheConfigRdfPipeFrame"/>
## Enable Apache RDF Pipeline Framework Lookup

**TODO: Add instructions for adding raptor utils directory to PATH.  This should probably be added to the apache envvars , and scrapped from there by set_env.sh, so that all of the site customization is in envvars.**

1. Configure the apache defaults
    * Copy over the RDF pipeline envvars file
    ```
    cd /etc/apache2/
    sudo mv envvars envvars.orig
    sudo cp $HOME/rdf-pipeline/apache2-config/envvars-ubuntu-14.04 envvars
    ```

    * Edit /etc/apache2/envvars.  
        * Search for the line that reads 
            ```
            export RDF_PIPELINE_DEV_DIR="<your RDF Pipeline checkout dir here>"
            ````

        * Replace the text in angle brackets with your pdf pipeline path e.g., ```/home/<your user>/rdf-pipeline.```

    * Set the 000-default configuration:
    ```
    cd /etc/apache2/sites-available
    sudo mv 000-default.conf 000-default.conf.orig
    sudo cp $HOME/rdf-pipeline/apache2-config/000-default 000-default.conf
    ```

    * Link the sites-enabled to sites-available
    ```
    cd /etc/apache2
    sudo mv sites-enabled sites-enabled.orig
    sudo ln -s sites-available sites-enabled
    ```

3. Enable perl in apache:
    ```
    sudo a2enmod perl
    sudo service apache2 restart
    ```

<a name="SpecMasterPipeDef"/>
## Specifying a master pipeline definition

If multiple hosts are used in a pipeline, each running the RDF Pipeline Framework, they should all use the same pipeline definition, which by default will be $DOCUMENT_ROOT/node/pipeline.ttl on each host. Two approaches for sharing a master pipeline definition:

* Copy the same pipeline definition to each host, perhaps using rsync and cron to periodically re-copy a master pipeline definition to all hosts. This approach will allow the pipeline to run fastest.
* Tell the RDF Pipeline Framework to read the master pipeline definition from an HTTP source, by setting environment variable RDF_PIPELINE_MASTER_URI to the URI of your pipeline definition in the apache2 configuration file, /etc/apache2/sites-available/default . 

    If set, the pipeline definition will be read from that URI and cached locally, ignoring $DOCUMENT_ROOT/node/pipeline.ttl . This approach is convenient, but it creates a single point of failure and it could slow down the pipeline if the master pipeline definition is downloaded too frequently. 

    To avoid dowloading it too frequently, by default the download frequency is throttled by an amount that may be specified by also setting the $RDF_PIPELINE_MASTER_DOWNLOAD_THROTTLE_SECONDS variable. If it is set to 0, the master pipeline definition will be requested on every pipeline request. If it is not set, it defaults to 3, which means that the master pipeline definition will only be re-downloaded (or at least checked for freshness) if at least 3 seconds have elapsed since it was last downloaded. 

    An example:
    ```
    <Location /node/>
        SetHandler perl-script
        PerlResponseHandler  RDF::Pipeline
        PerlSetEnv RDF_PIPELINE_DEBUG $DEBUG_CHANGES
        #
        # WARNING: If RDF_PIPELINE_MASTER_URI is set to a URI
        # that is hosted by this server, and the RDF Pipeline Framework
        # is unable to detect that it is on this server, then it
        # will cause an infinite HTTP request loop as soon as
        # this server receives an HTTP request for any node on
        # this server.  If any node requests on this server work, 
        # then there is no loop.
        PerlSetEnv RDF_PIPELINE_MASTER_URI http://localhost/node/myPipelineMaster.ttl
        # If desired, limit the frequence of getting
        # from $RDF_PIPELINE_MASTER_URI (default is 3):
        PerlSetEnv RDF_PIPELINE_MASTER_DOWNLOAD_THROTTLE_SECONDS 5
    </Location>
    ```

<a name="TestInstallation"/>
# Test your installation

<a name="SamplePipeFileNode"/>
## sample-pipeline-FileNode

The sample-pipeline-FileNode pipeline can be used to test the most basic functionality of the RDF Pipeline Framework, without using sesame.

1. If you previously ran the sample-pipeline-GraphNode (or another pipeline), clean out /var/www/node before trying sample-pipeline-FileNode:
    ```
    rm -r /var/www/node
    ```

2. As root, change to the RDF Pipeline Framework's installation directory and copy the sample pipeline to the web server directory:
    ```
    cp -rp doc/sample-pipeline-FileNode/www/* /var/www
    ```

3. If you didn't already, set $PATH and other environment variables so that you can run pipeline commands such as flushing the cache:
    ```
    cd $HOME/rdf-pipeline
    . set_env.sh
    ```

4. Flush the caches and run the pipeline:
    ```
    flush-caches
    curl http://localhost/node/both
    ```

It should produce the following output:
```
HELLO WORLD!
Goodbye
```

To understand what the pipeline does, examine the files in /var/www/node .

<a name="SamplePipeGraphNode"/>
## sample-pipeline-GraphNode

The sample-pipeline-GraphNode pipeline can be used to test the RDF Pipeline Framework using GraphNodes on the sesame server.

1. If you previously ran the sample-pipeline-FileNode, clean out _/var/www/node_ before trying sample-pipeline-GraphNode:
    ```
    rm -r /var/www/node
    ```

2. As root, change to the RDF Pipeline Framework's installation directory and copy the sample pipeline to the web server directory:
    ```
    cp -rp doc/sample-pipeline-GraphNode/www/* /var/www
    ```

3. Edit the pipeline definition at _/var/www/node/pipeline.ttl_ to adjust the hostname, port and/or repository name as needed in the SPARQL server connection details at the bottom:
    ```
    ##################################################################
    # Supply the SPARQL server connection details for nodes of type p:GraphNode 
    # on pipeline host http://localhost :
    p:GraphNode p:hostRoot
      ( "http://localhost" "http://localhost:8080/openrdf-workbench/repositories/rdf-pipeline-test" ) .
    ##################################################################
    ```

4. Create a sesame repository. Assuming you have installed sesame and the openrdf-workbench at _localhost:8080_, browse to [http://localhost:8080/openrdf-workbench/repositories/NONE/repositories] to see your current repositories. Create one called "rdf-pipeline-test": _http://localhost:8080/openrdf-workbench/repositories/NONE/create_ Specify:
    * Type: In Memory Store
    * ID: rdf-pipeline-test
    * Title: Test of RDF Pipeline Framework 

    Click Next, then specify:
    * Persist: No
    * Sync delay: 0 

    Click Create.

5. Set $PATH and other environment variables so that you can run pipeline commands such as flushing the cache:
    ```
    cd /home/dbooth/rdf-pipeline/trunk
    . set_env.sh
    ```

6. Flush the caches and run the pipeline:
    ```
    flush-caches
    curl http://localhost/node/willies
    ```

    It should produce the following output:
    ```
    @prefix : <http://example/> .
    @prefix foaf: <http://xmlns.com/foaf/0.1/> .

    :president25 foaf:familyName "McKinley" ;
	    foaf:givenName "Willy" .

    :president27 foaf:familyName "Taft" ;
	    foaf:givenName "Willy" .

    :president42 foaf:familyName "Clinton" ;
	    foaf:givenName "Willy" .
    ```

7. (OPTIONAL) Developer performance measurement using NYTProf: In /etc/apache2/apache2.conf add:
    ```
    ###### Perl performance profiling:
    PerlPassEnv NYTPROF
    PerlModule Devel::NYTProf::Apache
    ```

    The pipeline framework also writes some performance statistics to _/tmp/rdf-pipeline-timing.tsv_ , and it writes an activity log to _/tmp/rdf-pipeline-log.txt_

<a name="RedHatCentosNotes"/>
# Red Hat / CentOS Notes

The RDF Pipeline Framework has been run on CentOS, but as of this writing we do not yet have a complete installation procedure described for it. Here are some issues observed, not necessarily limited to Red Hat and CentOS linux:

* Things are in different places and called different things. For example apache is called httpd on Red Hat or CentOS. Also, the packages to install have different names, and are installed with yum instead of apt-get. 

* selinux causes problems with symbolic links (symlinks). The RDF Pipeline Framework itself does not create any symlinks, but it will fail if your system uses them and you have selinux enabled. Solution: Disable selinux.
    ```
    setenforce 0
    ```

* Tomcat and Apache run as different users. This can problems when apache creates a file tomcat needs to read, such as loading an RDF graph, if the default umask is too restrictive, such as 077. Solution: Set umask 022 in apache startup. 

* One server cannot access the other server -- could not connect to host. Tried [https://www.digitalocean.com/community/tutorials/how-to-setup-a-basic-ip-tables-configuration-on-centos-6] but that didn't fix it. 

    Temporary solution for testing: Disable the iptables firewall: [http://www.cyberciti.biz/faq/disable-linux-firewall-under-centos-rhel-fedora/]
    ```
    # service iptables save
    # service iptables stop
    # chkconfig iptables off
    ```

<a name="Troubleshooting"/>
# Troubleshooting
See  [Troubleshooting Your Installation](https://github.com/rdf-pipeline/framework/wiki/Troubleshooting-Your-Installation)