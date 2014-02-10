### Feature sets of the DNSCore

In order to give the administrator only the necessary configuration options for a specified feature set, the admin can
choose, when installing the DNSCore, between three feature sets:

1. (n)ode 
2. (p)res
3. (f)ull

This choice lets the installer deliver only the beans.xml with the necessary configuration.

TODO dependency injection
TODO config.properties.

### config.properties


### beans.xml

and for 
the best overview for the administrator, there exists a division


<pre>
> beans.xml

	-> beans.xml.node (This is the beans you see as beans.xml when you install your DNSCore with feature set (n)ode)
	    -> imports src/main/resources/META-INF/beans-infrastructure.pres.xml
            -> imports src/main/resources/META-INF/beans-infrastructure.common.xml
                  -> imports src/main/resources/META-INF/beans-infrastructure.core.xml    
       -> imports src/main/resources/META-INF/beans-workflow.ingest.xml  
       -> imports src/main/resources/META-INF/beans-workflow.retrieval.xml  
       -> imports src/main/resources/META-INF/beans-workflow.pipgen.xml  
       -> imports src/main/resources/META-INF/beans-workflow.other.xml  
	
	-> beans.xml.full (This is the beans you see as beans.xml when you install your DNSCore with feature set (f)ull)
	    -> imports src/main/resources/META-INF/beans-infrastructure.pres.xml
            -> imports src/main/resources/META-INF/beans-infrastructure.common.xml
                  -> imports src/main/resources/META-INF/beans-infrastructure.core.xml
       -> imports src/main/resources/META-INF/beans-workflow.ingest.xml  
       -> imports src/main/resources/META-INF/beans-workflow.retrieval.xml  
       -> imports src/main/resources/META-INF/beans-workflow.pipgen.xml  
       -> imports src/main/resources/META-INF/beans-workflow.other.xml  
       -> imports src/main/resources/META-INF/beans-workflow.presentation.xml  

	-> beans.xml.pres (This is the beans you see as beans.xml when you install your DNSCore with feature set (p)res)
		-> imports src/main/resources/META-INF/beans-infrastructure.pres.xml
            -> imports src/main/resources/META-INF/beans-infrastructure.common.xml
                  -> imports src/main/resources/META-INF/beans-infrastructure.core.xml
       -> imports src/main/resources/META-INF/beans-workflow.presentation.xml
</pre>