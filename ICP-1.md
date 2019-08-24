### Visualization Of Hadoop file with Hue
We have used Cloudera to do this Icp task.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP1/DOCUMENTATION/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_23_08_2019_19_50_49.png?raw=true)

To perform this Icp task we have used the given datasets shakespeare.txt and word_list.txt 
Next we have created a directory named hadoopfiles using the following command 
>>hdfs dfs -mkdir /hadoopfiles/

To load the files shakespeare.txt and word_list.txt we have used the following command
>>hdfs dfs copyFromLocal Desktop/ICP1/shakespeare.txt /hadoopfiles/
>>hdfs dfs copyFromLocal Desktop/ICP1/word_list.txt /hadoopfiles/

Now we have appended the two files and copied the output into a new file using the command
>>hdfs dfs -cat /hadoopfiles/shakespeare.txt /hadoopfiles/word_list.txt|hdfs dfs -put - /hadoopfiles/output.txt

Now to read the first 10 lines from the output file we got from appending the two files,we use the following command
>>hdfs dfs -cat /hadoopfiles/output.txt| head -10

similarly to read the last 10 lines we use the following command
>>hdfs dfs -cat /hadoopfiles/output.txt| tail -10

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP1/DOCUMENTATION/Screen%20Shot%202019-08-23%20at%207.54.13%20PM.png?raw=true)

Now we have create the third file and append it to the first two files
For that I have created a file sample.txt and placed a text inside it.
Now we have to append this sample.txt with 

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP1/DOCUMENTATION/Virtal%20box.png?raw=true)