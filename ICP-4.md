
pranitha karumanchi <pranitha.karumanchi99@gmail.com>
7:27 PM (11 minutes ago)
to me

ICP 4

NAME : PRANITHA SAROJ KARUMANCHI

CLASS ID: 10

### YOUTUBE VIDEO LINK:

Implementing Naïve Bayes method using scikit-learn library.

Here we have implemented Naive Bayes Classification method using scikit-learn library. We have used the iris data set and used cross validation to create training and testing parts.

### source code

Here we have imported the data set which is iris data set and also all the libraries that are used in the program. Later we took the first five values of the data set and then splitted the data set into independent and dependent variables.

![](https://github.com/pranithakarumanchi99/CS5590_PYTHON-DL-SESSION2/blob/master/ICP4/documentation/1.2.PNG)

Here we have splitted the data set into training set and testing set and later fitted the naive bayes classification. Also found and printed the accuracy of the training and testing sets.

![](https://github.com/pranithakarumanchi99/CS5590_PYTHON-DL-SESSION2/blob/master/ICP4/documentation/1.3.PNG)

Here we have plotted the Test prediction and test values on graph.

![](https://github.com/pranithakarumanchi99/CS5590_PYTHON-DL-SESSION2/blob/master/ICP4/documentation/1.4.PNG)


### Output:

So here in output we got the accuracy of both the training and testing parts.

The accuracy of training set is 0.95 and of testing set is 1.0

![](https://github.com/pranithakarumanchi99/CS5590_PYTHON-DL-SESSION2/blob/master/ICP4/documentation/1op.PNG)

![](https://github.com/pranithakarumanchi99/CS5590_PYTHON-DL-SESSION2/blob/master/ICP4/documentation/1graph.PNG)

2.Implement linear SVM method using scikit library. Use the same dataset above. 

3.use the SVM with RBF kernel on the same dataset. How the result changed?

Here in this program we have used Support Vector Machine Classification using linear and RBF Kernel.

### Source Code:
![](https://github.com/pranithakarumanchi99/CS5590_PYTHON-DL-SESSION2/blob/master/ICP4/documentation/2.1.PNG)

Here we have fitted the SVM classification to the training and testing sets with linear kernel. Also found the accuracy of both the sets.
![](https://github.com/pranithakarumanchi99/CS5590_PYTHON-DL-SESSION2/blob/master/ICP4/documentation/2.2.PNG)

Here we have fitted the SVM classification to the training and testing sets with RBF Kernel on the same data set. Also found the accuracy of both the sets.
![](https://github.com/pranithakarumanchi99/CS5590_PYTHON-DL-SESSION2/blob/master/ICP4/documentation/2.3.PNG)

### OUTPUT:
![](https://github.com/pranithakarumanchi99/CS5590_PYTHON-DL-SESSION2/blob/master/ICP4/documentation/2%2C3op.PNG)

So when compared the accuracy of the training and testing parts of the sets using both Naive Bayes and SVM method, we got more accuracy for Naive Bayes theorem than Linear SVM. This is because the assumption of independence in Naive Bayes Classification is satisfied by the variable of the iris data set taken here. Thereby, as the degree of class overlapping is small Naive Bayes got higher accuracy in this case.

Also when we implement the RBF SVM method we got same accuracy for the training parts where as the accuracy for testing parts differ. We got more accuracy for linear SVM method than RBF SVM classification.