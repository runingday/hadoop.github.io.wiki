# INTRODUCING APACHE HADOOP YARN
+ I’m thrilled to announce that the Apache Hadoop community has decided to promote the next-generation Hadoop data-processing framework, i.e. YARN, to be a sub-project of Apache Hadoop in the ASF!
- 我很高兴的宣布: Apache Hadoop 社区已决定推广下一代Hadoop 数据处理框架，即YARN,成为ASF中Apache Hadoop的子项目. 

+ **Apache Hadoop YARN** joins Hadoop Common (core libraries), Hadoop HDFS (storage) and Hadoop MapReduce (the MapReduce implementation) as the sub-projects of the Apache Hadoop which, itself, is a Top Level Project in the Apache Software Foundation. Until this milestone, YARN was a part of the Hadoop MapReduce project and now is poised to stand up on it’s own as a sub-project of Hadoop.
- **Apache Hadoop YARN** 作为Apache Hadoop的子项目加入了hadoop共用（核心库）,Hadoop HDFS (存储）和 Hadoop MapReduce (Mapreduce的实现），它本身在Apache软件基金会是一个顶级项目。在这个里程碑之前，YARN是Hadoop MapReduce项目的一部分，现在已经准备好单独作为Hadoop的子项目. 

+ In a nutshell, Hadoop YARN is an attempt to take Apache Hadoop beyond MapReduce for data-processing.
- 简而言之，Hadoop Yarn 试图使 Apache Hadoop在数据处理上超越MapReduce。 

+ As folks are aware, Hadoop HDFS is the data storage layer for Hadoop and MapReduce was the data-processing layer. However, the MapReduce algorithm, by itself, isn’t sufficient for the very wide variety of use-cases we see Hadoop being employed to solve. With YARN, Hadoop now has a generic resource-management and distributed application framework, where by, one can implement multiple data processing applications customized for the task at hand. Hadoop MapReduce is now one such application for YARN and I see several others given my vantage point – in future you will see MPI, graph-processing, simple services etc.; all co-existing with MapReduce applications in a Hadoop YARN cluster.
- 大家都知道，Hadoop HDFS是Hadoop的数据存储层，MapReduce是数据处理层。但是，MapReduce算法本身并不足以满足我们所看到的Hadoop用于解决各种用例。 通过YARN, Hadoop现在拥有一个通用的资源管理和分布式应用程序框架，为实现手头任务，可以在其中定制多个数据处理程序。现在MapReduce是Yarn的一个这样的应用程序。我看到的其他几个展示给我有利的观点。在将来，你会看到MPI,图像处理，简单的服务等; 所有这些都与Hadoop Yarn集群中的MapReduce应用程序共存.    

## IMPLICATIONS FOR THE APACHE HADOOP DEVELOPER COMMUNITY
+ I’d like to take a brief moment to walk folks through the implications of making Hadoop YARN as a sub-project, particularly for members of the Hadoop developer community.
- 我想花一点时间来说明将Hadoop YARN作为子项目的意义，尤其是对于Hadoop开发社区的成员。

+ We will now see a top-level hadoop-yarn-project source folder in Hadoop trunk.
- 我们将在Hadoop主干中看到一个高级的hadoop-yarn-project源文件夹
+ We will now use a separate jira project for issue tracking for YARN i.e. 
- 我们将使用一个单独的jira项目来跟踪YARN的问题，即 https://issues.apache.org/jira/browse/YARN 
+ We will also use a new yarn-dev@hadoop.apache.org mailing list for collaboration.
- 我们还将使用新的yarn-dev@hadoop.apache.org邮件列表进行协作
+ We will continue to co-release a single Apache Hadoop release that will include the Common, HDFS, YARN and MapReduce sub-projects.
- 我们将继续发布一个单独的Apache Hadoop 版本，其中包括Common, HDFS, YARN和MapReduce子项目。 
+ If you would like to play with YARN please download the latest hadoop-2 release from the ASF and start contributing – either to core YARN sub-project or start building your cool application on top!
- 如果你想参与YARN的乐趣，请从ASF下载最新的Hadoop-2版本并开始贡献-要么是核心YARN子项目，要么开始构建您的应用!
+ Please do remember that hadoop-2 is still deemed alpha quality by the Apache Hadoop community, but YARN itself shows a lot of promise and we are excited by the future possibilities!
- 请记住，Hadoop-2仍然被Apache Hadoop社区认为是alpha特性，但是YARN本身显示出许多希望，我们对未来的可能性感到兴奋。 


## CONCLUSION
+ Overall, having Hadoop YARN as a sub-project of Apache Hadoop is a significant milestone for Hadoop several years in the making. Personally, it is very exciting given that this journey started more than 4 years ago with https://issues.apache.org/jira/browse/MAPREDUCE-279. It’s a great pleasure, and honor, to get to this point by collaborating with a fantastic community that is driving Apache Hadoop.
- 总的来说，将Hadoop YARN作为Apache Hadoop的子项目是Hadoop几年来的一个重要里程碑。就个人而言，这是一次非常令人兴奋的事情，因为这个旅程始于4年前的https://issues.apache.org/jira/browse/MAPREDUCE-279。通过与推动Apache Hadoop的社区合作来实现这一点，我感到非常高兴与荣幸。 
## 文章出自
https://hortonworks.com/blog/introducing-apache-hadoop-yarn/