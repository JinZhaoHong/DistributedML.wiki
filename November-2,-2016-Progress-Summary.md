# Finished:
(1) Now integrated the HDFS API into the Java DataServer program. The Program directly reads input csv files from HDFS and save the output file in HDFS.

(2) Maven production environment.

(3) Installing and running the pseudo-distributed mode HDFS

# To do:
(1) Create an automated process of storing the initial csv files from Yahoo! Finance into HDFS (So write a new class in Java doing this).

(2) Write an aggregate configuration file to include all the necessary HDFS information. From then on the Data server should read all its configuration from this file (provide a level of abstraction and make it more maintainable).

(3) Setting RSA Keys

