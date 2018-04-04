# OSGi
- [Introduction](http://www.vogella.com/tutorials/OSGi/article.html)
- [OSGi Services Tutorial](http://www.vogella.com/tutorials/OSGiServices/article.html#using-the-osgi-service-api)
- [OSGI org.slf4j.impl dependency](https://stackoverflow.com/a/31418354)
  - API bundle depends on an implementation package (bad design?)

## [Apache Felix](http://felix.apache.org/)
- [Quote Service Tutorial](http://www.vogella.com/tutorials/OSGiServices/article.html) using Felix
  - Create `IQuoteService`, `QuoteService` and `QuoteConsumer` as described in the tutorial
  - Export Plugins as `Deployable plug-ins and fragments` as described in the tutorial
  - To use declarative services in Felix only [Service Component Runtime (SCR)](http://felix.apache.org/documentation/subprojects/apache-felix-service-component-runtime.html) (Apache implementation of declarative services) is needed
  - install and start all bundles using `start file:/path/bundle.jar` command
 