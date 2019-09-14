### Name : Bhargavi Saipoojitha
### Class ID : 12

### Task:
### To Create a Map-Reduce Program for matrix multiplication.

### Tools:
**Cloudera**
**Virtual Box**
**Java**
**Hadoop**

### Approach
In this we have two phases that are map and reduce and one main class for the matrix multiplication. Suppose we have two matrices as m and n and in the mapper phase, for each element in both matrices are divided into the key and value pairs so the tuples for m matrix is in the form of (i,j,mij) and n matrix tuples are (j,k,njk). In this phase the key and value pairs are formed in the form of (i,k)(m,j,mij). After this it goes to the reducer phase where the pre-processing is done which meant the inner product of the first element in the first row and first element in the first column of the second matrix and this goes on and we get A*B matrix and each element in the result matrix is the unit of computation.

### Code Screenshots:
![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_19_42_35.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_19_43_50.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_19_44_04.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_19_44_19.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_19_44_34.png?raw=true)

Output:

Input Matrix : 

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_19_47_24.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_19_44_52.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_19_45_04.png?raw=true)

Output Matrix : 

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_19_54_08.png?raw=true)

Output Visualization in Hue : 

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_10_49.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_11_25.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_12_14.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_13_06.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_13_22.png?raw=true)

Output Visualization with Hue : 

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_08_14.png?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP3/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_08_32.png?raw=true)

