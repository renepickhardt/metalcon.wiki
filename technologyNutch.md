See [[simpleNutchSolrSetup]] for a sample setup of Nutch.

See [[setupZookeeperHadoopHbaseTomcatSolrNutch]] for an advanced setup.

## Glossary

* **batchId**

  When *generating* URLs to be *fetched* later, a batchId can be assigned to a batch of generated URLs. This allows you to first generate multiple batches of URLs, and then fetch them later one after another without having to wait for one big fetch to finish.

* **crawlId**

  Identifier that describes a crawl. Might it be useful to just use timestamps to generate crawlIds?

## Sources

* [Nutch2Crawling](http://wiki.apache.org/nutch/Nutch2Crawling): describes the nutch crawl jobs: *generate*, *fetch*, *parse*, *updatedb*.
* [Understanding the columns/fields in Nutch 2.0 Webpage](http://nlp.solutions.asia/?p=232)
* [How to re-crawl with Nutch](http://pascaldimassimo.com/2010/06/11/how-to-re-crawl-with-nutch/)
* [NewScoring](http://wiki.apache.org/nutch/NewScoring) (Seems to be outdated, despite its name)