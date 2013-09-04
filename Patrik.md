## TODOS (05.09)

+ Review implementation of lucene indexing of common preferences (like-button)
+ Implement persistence using MongoDB
+ Implement diagnosis (time, maybe diskhits)

## notes


## current objectives
+ define likebutton protocol
+ implement data queries
+ get in touch with current java development style
    + build/deployment
    + TDD

## future objectives

+ make familiar with [HBase](technologyHBase) and [Hadoop](technologyHadoop)
    + find and document performance tweaks
    + benchmarking
+ get [Mahout](technologyMahout) integrated using HBase as data store
    + figuring out if it's either better to controll mahout via POJO or invoking via bash
        + understanding the mahout bash script
    + do some number crunching based on the wikipedia dataset
        + writing simple data integration
        + (sharded) file output
        + get data into hadoop and read by recommender engine
        + perhaps writing the results back to hadoop or eventually into hbase
+ define security tests

## mahout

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

## Hadoop

### interaction

    import java.io.File;
    import java.io.IOException;
    
    import org.apache.hadoop.conf.Configuration;
    import org.apache.hadoop.fs.FileSystem;
    import org.apache.hadoop.fs.FSDataInputStream;
    import org.apache.hadoop.fs.FSDataOutputStream;
    import org.apache.hadoop.fs.Path;
    
    public class HDFSHelloWorld {
    
      public static final String theFilename = "hello.txt";
      public static final String message = "Hello, world!\n";
    
      public static void main (String [] args) throws IOException {
   
        Configuration conf = new Configuration();
        FileSystem fs = FileSystem.get(conf);
   
        Path filenamePath = new Path(theFilename);
   
        try {
          if (fs.exists(filenamePath)) {
            // remove the file first
            fs.delete(filenamePath);
          }
   
          FSDataOutputStream out = fs.create(filenamePath);
          out.writeUTF(message;
          out.close();
   
          FSDataInputStream in = fs.open(filenamePath);
          String messageIn = in.readUTF();
          System.out.print(messageIn);
          in.close();
        } catch (IOException ioe) {
          System.err.println("IOException during operation: " + ioe.toString());
          System.exit(1);
        }
      }
    }

### Links
http://www.ibm.com/developerworks/java/library/j-mahout/

http://girlincomputerscience.blogspot.de/2010/11/apache-mahout.html

[Itembased Collaborative Filtering](https://cwiki.apache.org/confluence/display/MAHOUT/Itembased+Collaborative+Filtering)