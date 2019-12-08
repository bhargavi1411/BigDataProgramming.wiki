Name : Bhargavi Saipoojitha Chennupati
Class Id : 4

Topic : Apache SparkMLIBask 

Task 1 : Classification

A.Naïve Bayes
Naive Bayes is a simple multiclass classification algorithm with the assumption of independence between every pair of features. Naive Bayes can be trained very efficiently. Within a single pass to the training data, it computes the conditional probability distribution of each feature given label, and then it applies Bayes’ theorem to compute the conditional probability distribution of label given an observation and use it for prediction. NaiveBayes implements multinomial naive Bayes. It takes an RDD of LabeledPoint and an optional smoothing parameter lambda as input, an optional model type parameter (default is “multinomial”), and outputs a NaiveBayesModel, which can be used for evaluation and prediction. Bayes’ Theorem is stated as: P(h|d) = (P(d|h) * P(h)) / P(d)

Code Screenshots : 

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP14/Documentation/File-Naive6.png?raw=true)
![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP14/Documentation/File-Naive7.png?raw=true)

Output Screenshots : 

![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP14/Documentation/File-Naive2.png?raw=true)
![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP14/Documentation/File-Naive3.png?raw=true)
![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP14/Documentation/File-Naive4.png?raw=true)



![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP14/Documentation/File-Naive5.png?raw=true)
![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP14/Documentation/File-Naive2.png?raw=true)
![](https://github.com/bhargavi1411/BigDataProgramming/blob/master/ICP14/Documentation/File-Naive1.png?raw=true)