## notes

### mahout

example Data set
http://www.grouplens.org/node/73

format of **rating.dat** `UserID::MovieID::Rating::Timestamp`

alter to following representation `userid,itemid,rating`

    $ bin/mahout recommenditembased --input ratings.dat --usersFile user.dat --numRecommendations 2
    --output output/ --similarityClassname SIMILARITY_PEARSON_CORRELATION

* **usersFile**: users for which you want to calculate recommendations
* **input**: linked data between users and items

    DataModel model = new FileDataModel(new File("data.txt"));
    Recommender recommender = new
    SlopeOneRecommender(model);
    Recommender cachingRecommender = new
    CachingRecommender(recommender);

### Links
http://www.ibm.com/developerworks/java/library/j-mahout/

http://girlincomputerscience.blogspot.de/2010/11/apache-mahout.html

[Itembased Collaborative Filtering](https://cwiki.apache.org/confluence/display/MAHOUT/Itembased+Collaborative+Filtering)

## current objectives

+ get in touch with current java development style
    + build/deployment
+ make familiar with [HBase](technologyHBase) and [Hadoop](technologyHadoop)
    + find and document performance tweaks
    + benchmarking
+ get [Mahout](technologyMahout) integrated using HBase as data store



## future objectives
+ define likebutton protocol
+ implement data queries
+ ...
+ define security tests

