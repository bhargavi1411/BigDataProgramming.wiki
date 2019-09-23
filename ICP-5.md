### Name : Bhargavi Saipoojitha Chennupati

### Class ID : 4
 
### Hadoop and SQL Transfer Tool - Sqoop

### Part-1:
 1. First you need to start the mysql service.
    
    To start mysql you need to type the command "sudo service mysqld start"

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_24_18.png?raw=true)

2.List the databases and create a database and use that database.
 
  To list existing databases we use the command 'show databases'.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_24_54.png?raw=true)

To create a new database we use the command 'create database databasename'.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_25_25.png?raw=true)

To use the existing database we use the command ' use databasename'.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_26_19.png?raw=true)

3. Create a table.

   To create a table, we use the command 'create table tablename( );

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_40_00.png?raw=true)

4. Insert values into the table and display the table .

   To insert values into the table, we use the command ' insert into tablename values ( );

   To display the table we use the command 'select *from tablename'

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_42_23.png?raw=true)

5.Import the table  from sql to hadoop using sqoop as shown below.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_48_36.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_47_43.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_49_51.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_10_51_01.png?raw=true)

6.Importing to a target directory using sqoop as shown below.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_11_09_38.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_11_10_45.png?raw=true)

7.Exporting table
Table acad2 created in mysql for exporting from hadoop to sql.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_11_17_12.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_11_31_16.png?raw=true)




Part 3 : 

1.created a table 'stocks' and described stocks table.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_11_52_12.png?raw=true)

2. Loaded stocks.csv into stocks table and displayed stocks table.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_11_55_42.png?raw=true)

3.Create a table stocks in mysql and export the hive table to mysql using sqoop.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_11_58_59.png?raw=true)

4. Compute Statistics

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_12_00_19.png?raw=true)

5.To Compute Word count

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_12_02_08.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_12_02_16.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_12_01_49.png?raw=true)

6.For identfying patterns

a) To identify the stocks where difference b/w open and close prices is less than $2.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/Screen%20Shot%202019-09-23%20at%202.08.30%20PM.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_12_03_34.png?raw=true)

b)Top 10 volumes for ibm stocks.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_12_02_56.png?raw=true)

c)To identify stock with the maximum volume(val5) and show it's adjusted closing price(val6), closing price(val4).

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/Screen%20Shot%202019-09-23%20at%202.08.47%20PM.png?raw=true)

d)Using regular expression to identify a given input.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_21_09_2019_12_38_29.png?raw=true)