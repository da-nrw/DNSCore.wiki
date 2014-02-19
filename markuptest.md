1. Get a properties file 
[template](https://github.com/da-nrw/DNSCore/blob/master/ContentBroker/src/main/conf/config.properties.dev). Note that this document
can change from time to time and therefore is bound to a specific version of DNSCore. If in doubt you can get a config which fits your
version in the appropriate source code branch of the release you want to install.
1. Save the file as config.properties.
1. Replace CONTENTBROKER_ROOT by somewhere.

    
      localNode.userAreaRootPath=somewhere/storage/user
       localNode.ingestAreaRootPath=[somewhere]/storage/ingest
     localNode.workAreaRootPath=[somewhere]/storage/work
     localNode.dipAreaRootPath=[somewhere]/storage/dip
      localNode.gridCacheAreaRootPath=[somewhere]/storage/grid

TODO fake ffmpeg.sh