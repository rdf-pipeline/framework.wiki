# Introduction

The RDF Pipeline Framework has a few configuration parameters that are set in the apache configuration file /etc/apache2/sites-available/default on Ubuntu 12.04 within the <Location /node/> block. A configuration parameter is set using the PerlSetEnv directive to set an environment variable that will be seen by the Framework. PerlSetEnv takes two space-separated arguments: one for the name of the environment variable to set, and the other for its value, such as:
```
<Location /node/>
      SetHandler perl-script
      PerlSetEnv RDF_PIPELINE_DEBUG $DEBUG_CHANGES
      PerlResponseHandler  RDF::Pipeline
</Location>
```

The value is passed as a string literal, so in the above example, RDF_PIPELINE_DEBUG will receive the string literal '$DEBUG_CHANGES'.

# Single threading

Apache2 normally uses multiple processes, with each process having multiple threads.  But multi-threading seems to cause file locking (used by HashLog.pm) to not work correctly, resulting in corrupt state and deadlocks.  To prevent this problem, apache2 should be configured to use multiple processes but limit each process to a single thread, by setting `ThreadsPerChild` to `1`:

```
#### dbooth added 9/19/21:
# Limit apache2 to one thread per process, because I am suspecting
# problems caused by thread conflicts.
# https://httpd.apache.org/docs/2.4/mod/worker.html
<IfModule mpm_event_module>
    StartServers             2
    ThreadsPerChild          1
    MaxConnectionsPerChild   0
    ServerLimit              64
    MinSpareThreads          1
    MaxSpareThreads          1
    MaxClients               64
    MaxRequestWorkers        64
</IfModule>
```


# Master pipeline definition

When a pipeline has nodes hosted on multiple servers, by default each host must have its own pipeline definition (pipeline.ttl). To instead have all hosts read a single master pipeline definition from one host, the RDF_PIPELINE_MASTER_URI environment variable must be set in each host apache configuration file to specify the URI from which the pipeline definition should be read. If it is specified, the local pipeline.ttl will be ignored. To prevent user confusion, it is wise to delete the pipeline.ttl file from each host (except the master) if the Framework is configured to use a master.

Since the Framework normally checks for changes to the pipeline definition on every request, use of a (non-local) master pipeline definition could unacceptably slow down the pipeline. To prevent this problem, the Framework throttles the frequency with which it checks for changes to the master. The default is 5 seconds, but it may be changed by setting the RDF_PIPELINE_MASTER_DOWNLOAD_THROTTLE_SECONDS environment variable.
```
<Location /node/>
      SetHandler perl-script
      PerlSetEnv RDF_PIPELINE_DEBUG $DEBUG_CHANGES
      PerlSetEnv RDF_PIPELINE_MASTER_URI http://localhost/node/master.ttl
      PerlSetEnv RDF_PIPELINE_MASTER_DOWNLOAD_THROTTLE_SECONDS 5
      PerlResponseHandler  RDF::Pipeline
</Location>
```

# Debug level

Debug information is written to the apache2 error log, /var/log/apache2/error.log on Ubuntu 12.04. The $RDF_PIPELINE_DEBUG environment variable controls the amount of debugging detail:
```
<Location /node/>
      SetHandler perl-script
      PerlSetEnv RDF_PIPELINE_DEBUG $DEBUG_CHANGES
      PerlResponseHandler  RDF::Pipeline
</Location>
```

Debug levels start from 0 (debugging off, only warnings and errors are logged) and go up from there. Look at the RDF::Pipeline source code to see what the levels mean. They maybe specified numerically or symbolically, such as $DEBUG_CHANGES.