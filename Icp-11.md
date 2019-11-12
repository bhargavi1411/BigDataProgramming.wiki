### Name : Bhargavi Saipoojitha Chennupati

### Class Id : 4 

### Task : Apache Spark Streaming

### Task 1 : Spark Streaming using Log File Generator

Below is the code screenshot for generating log files and doing the word count on each log file.

Log file generator code:

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/1/Log_file_Gen_code.JPG?raw=true)

Word Count On each log file code:

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/1/word_count_from_each_logFile_code.JPG?raw=true)
Output:

First execute streaming.py and after some time execute file.py.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/1/output_1.JPG?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/1/output_2.JPG?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/1/output_3.JPG?raw=true)

### 2.Spark Streamingfor TCP Socket: 

Below is the code screenshot for streaming words through a port number 5000 and the word count appears in the terminal of pycharm.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/2/code_word_count.JPG?raw=true)

Output:

First start the port through netcat in command prompt and then execute wordcount.py.

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/2/output_1.JPG?raw=true)

Below is the code screenshot for file streaming through tcp socket and doing the word count:

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/2/code_word_count_automatic_from_socket_listen.JPG?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/2/socket_listen_code_file_stream.JPG?raw=true)

Output:

First execute socketlisten.py and then after execute fullwordcount.py .

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/2/output_socket_listen.JPG?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/2/output_word_count_automatic_from_socket.JPG?raw=true)

Bonus : 
Spark Streaming for Character Frequency using TCP Socket.

Below is the code for streaming character frequency using spark streaming:

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/3/char_freq_code.JPG?raw=true)

Output:

First start the netcat in command prompt with port number 5000 and then execute charfreq.py .

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/3/output_1.JPG?raw=true)

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP%2011/3/output_2.JPG?raw=true)