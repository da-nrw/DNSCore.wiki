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