<a name="Troubleshooting"/>
# Troubleshooting

Tips:
* Check the apache2 log for errors:
    ```
    tail -n 20 /var/log/apache2/error.log
    ```

* Check the RDF Pipeline log file: /tmp/rdf-pipeline-log.txt
* Make sure your environment variables are set so that you can issue pipeline commands while testing:
    ```
    cd /home/dbooth/rdf-pipeline/trunk
    . set_env.sh
    ```

* Flush the pipeline caches:
    ```
    flush-caches
    ```
    
* Restart apache:
    ```
    sudo service apache2 restart
    ```

<a name="SymptomsSolutions"/>
## Symptoms and solutions

1. **Symptom:** An updater is output verbatim instead of being run, like this:
    ```
    $ curl http://127.0.0.1/node/both
    #! /bin/sh
    # Inputs are passed positionally as filenames
    # Concatenate the content of the two input files:
    cat $1 $2
    ```

    * **Potential solution:**
        *  The hostname in your test URI may be wrong.  Try localhost instead of 127.0.0.1:
            ```
            $ curl http://localhost/node/both
            HELLO WORLD!
            Goodbye
            ```
        *  The files in /etc/apache2/site-enabled/ need a .conf extension

    * **Other possible diagnoses:**
        * mod_perl2 may not be configured correctly.
        * File permissions for $DOCUMENT_ROOT or its ancestors may be wrong.  The
RDF Pipeline Framework needs to be able to *write* to this directory
(for its caches) and *execute* files in this directory (for updaters),
        * The sesame server URI was specified incorrectly, such as [http://192.168.1.125:8080/openrdf-sesame ]instead of [http://localhost:8080/openrdf-sesame] .

    To determine whether the RDF Pipeline Framework ran at all, see if its debugging log file was created:
    ```
    # ls /tmp/rdf-pipeline-log.txt
    ls: cannot access /tmp/rdf*: No such file or directory
    ```

    If not, then: 
        1. verify that mod_perl2 is installed: perl -Mmod_perl2 < /dev/null}}} should return with no error); 
        2. check its configuration

2. **Symptom:** If you see this in the apache2 error log _/var/log/apache2/error.log_ it
means that you did not download the required perl modules or perl for some
reason cannot find them:
    ```
    [client 127.0.0.1] failed to resolve handler `RDF::Pipeline': Can't locate WWW/Mechanize.pm in @INC (@INC contains: /home/dbooth/rdf-pipeline/trunk/RDF-Pipeline/lib /etc/perl /usr/local/lib/perl/5.14.2 /usr/local/share/perl/5.14.2 /usr/lib/perl5 /usr/share/perl5 /usr/lib/perl/5.14 /usr/share/perl/5.14 /usr/local/lib/site_perl . /etc/apache2) at /home/dbooth/rdf-pipeline/trunk/RDF-Pipeline/lib/RDF/Pipeline.pm line 158.\nBEGIN failed--compilation aborted at /home/dbooth/rdf-pipeline/trunk/RDF-Pipeline/lib/RDF/Pipeline.pm line 158.\nCompilation failed in require at (eval 3) line 2.\n
    ```

    If the permissions are wrong then perl may not find them even though they are there.

3.  **Symptom:** HTTP 500 Iternal Server Error occurred while testing:
    ```
    curl http://localhost/node/both
    <!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
    <html><head>
    <title>500 Internal Server Error</title>
    . . . 
    ```

    and this error was in the apache2 error log /var/log/apache2/error.log :
    ```
    [client 127.0.0.1] failed to resolve handler `RDF::Pipeline': Can't locate Digest/MD4.pm in @INC (@INC contains: /home/dbooth/rdf-pipeline/trunk/RDF-Pipeline/lib /etc/perl /usr/local/lib/perl/5.14.2 /usr/local/share/perl/5.14.2 /usr/lib/perl5 /usr/share/perl5 /usr/lib/perl/5.14 /usr/share/perl/5.14 /usr/local/lib/site_perl . /etc/apache2) at /home/dbooth/rdf-pipeline/trunk/RDF-Pipeline/lib/RDF/Pipeline.pm line 159.\nBEGIN failed--compilation aborted at /home/dbooth/rdf-pipeline/trunk/RDF-Pipeline/lib/RDF/Pipeline.pm line 159.\nCompilation failed in require at (eval 3) line 2.\n
    ```

    This was caused because the installation of perl module Digest::MD4 failed due to the lack of a C compiler:
    ```
    # cpan Digest::MD4
    Going to read '/root/.cpan/Metadata'
    Database was generated on Thu, 24 Apr 2014 14:17:02 GMT
    Running install for module 'Digest::MD4'
    Running make for M/MI/MIKEM/DigestMD4/Digest-MD4-1.9.tar.gz
    Checksum for /root/.cpan/sources/authors/id/M/MI/MIKEM/DigestMD4/Digest-MD4-1.9.tar.gz ok

    CPAN.pm: Going to build M/MI/MIKEM/DigestMD4/Digest-MD4-1.9.tar.gz

    Checking if your kit is complete...
    Looks good
    Writing Makefile for Digest::MD4
    Writing MYMETA.yml
    cp MD4.pm blib/lib/Digest/MD4.pm
    /usr/bin/perl /usr/share/perl/5.14/ExtUtils/xsubpp  -typemap /usr/share/perl/5.14/ExtUtils/typemap -typemap typemap  MD4.xs > MD4.xsc && mv MD4.xsc MD4.c
    cc -c   -D_REENTRANT -D_GNU_SOURCE -DDEBIAN -fstack-protector -fno-strict-aliasing -pipe -I/usr/local/include -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64 -O2 -g   -DVERSION=\"1.9\" -DXS_VERSION=\"1.9\" -fPIC "-I/usr/lib/perl/5.14/CORE"   MD4.c
    /bin/sh: 1: cc: not found
    make: *** [MD4.o] Error 127
      MIKEM/DigestMD4/Digest-MD4-1.9.tar.gz
      /usr/bin/make -- NOT OK
    'YAML' not installed, will not store persistent state
    Running make test
      Can't test without successful make
    Running make install
    Make had returned bad status, install seems impossible
    ```

    **Solution:** Install build-essential (which includes various things needed
for compilation), then try again to install Digest::MD4 :
    ```
    sudo apt-get update
    sudo apt-get install build-essential
    cpan Digest::MD4
    ```

4. **Symptom:** Unknown repository:
    ```
    $ curl http://localhost/node/willies
    Unknown repository: rdf-pipeline-test
    ```

    * **Potential solution:** You need to create the sesame repository rdf-pipeline-test. See the section on [sample-pipeline-GraphNode](#SamplePipeGraphNode).

5. **Symptom:** Missing perl modules:
    ```
    The module XML::NamespaceFactory isn't available on CPAN.
    ```

    **Solution:**
    ```
    sudo apt-get update
    sudo apt-get -y install libxml-namespacefactory-perl
    ```

6. **Symptom:** Invalid command 'PerlRequire' when restarting apache:
    ```
    # service apache2 restart
    Syntax error on line 6 of /etc/apache2/sites-enabled/000-default:
    Invalid command 'PerlRequire', perhaps misspelled or defined by a module not included in the server configuration
    Action 'configtest' failed.
    The Apache error log may have more information.
    failed!
    ```

    **Solution:** Perl module needs to be enabled in apache.  Run these commands:
    ```
    sudo a2enmod perl
    sudo service apache2 restart
    ```

7. **Symptom:** openrdf-workbench gives an "Invalid Server URL" error when 
attempting to set the server URL at [http://localhost:8080/openrdf-workbench/repositories/NONE/server]

    **Possible solution:** Ownership of /usr/share/tomcat7 directory maybe wrong.  Try accessing the sesame backend directly, by browsing to [http://localhost:8080/openrdf-sesame/] .   If you get a java
exception with a stack trace that says (among other things):
    ```
    java.io.IOException: Unable to create logging directory /usr/share/tomcat7/.aduna/openrdf-sesame/logs
    ```

    then check the ownership and change it:
    ```
    ls -ld /usr/share/tomcat7
    sudo chown -R tomcat7:tomcat7 /usr/share/tomcat7
    sudo service apache2 restart
    ```
8. **Symptom:** 500 Internal Server Error / Permission denied.  Permission error occurs when testing, or     /var/log/apache2/error.log says:

    ```mkdir /var/www/cache/URI: Permission denied at /home/dbooth/rdf-pipeline/trunk/RDF-Pipeline/lib/RDF/Pipeline.pm line 2649```

    **Possible solution 1:** Group permissions may be wrong in /var/www .  Permissions should be:

    ```$ ls -ld /var/www
drwxrwsr-x 7 www-data www-data 4096 Oct 16 02:28 /var/www
$ ls -ld /var/www/cache
drwxrwsr-x 5 dbooth www-data 4096 Jun 30  2014 /var/www/cache
$ ls -l /var/www
total 32
drwxrwsr-x 4 www-data www-data 4096 Oct 16 02:28 cache
-rw-rw-r-- 1 dbooth   www-data 9326 Oct 16 00:45 favicon.ico
drwxrwsr-x 3 www-data www-data 4096 Oct 16 02:28 lm
drwxrwsr-x 2 dbooth   www-data 4096 Oct 16 00:45 node
drwxrwsr-x 2 dbooth   www-data 4096 Oct 16 00:45 ont
drwxrwsr-x 2 dbooth   www-data 4096 Oct 16 02:28 test```

    Note: (a) the 's' in the permissions, indicating the [setgid](http://stackoverflow.com/questions/25286587/how-to-set-setgid-in-ubuntu) bit; and (b) all files and directories under /var/www are group writeable.

    **Possible solution 2:** The problem could also be caused if the permissions were set wrong in a regression test that you are attempting to run, because tar will try to restore those permissions when it installs the test files into /var/www in preparation for running the test.

    **Possible solution 3:** The problem also could be that umask is not being set when apache2 starts.  Check the [installation instructions](https://github.com/rdf-pipeline/framework/wiki/Manual-Installation) for setting umask.

