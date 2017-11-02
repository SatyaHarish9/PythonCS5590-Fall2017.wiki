Implementation of Logistic Regression

Introduction:
Logistic regression is a technique of classification in machine learning. Basically, it used to classify the values from 0-9 for a specified input, whereas linear regression predicts the continuous value. Here, we are using logistic regression to classify the image as digits from 0-9.
Workflow:
We do import all the necessary libraries. Then, we define the flags and store the data in flag structure. Then we import the MNIST data set and do the data processing which is to organize the data into dictionaries. Our first step is to
extract the digits 0's and 1's from the dataset when we process it. Then we create training and the test data sets. Then, we define the graphs and parameters. Then, we implement the logistic regression on the data points. Placeholders are defined in the logic to put the desired values in graphs and then we calculate the loss and accuracy of the model. The function which we are using to calculate the loss is tf.nn.softmax_cross_entropy_with_logits. It predicts the probability for each class for decision making. Then we define summaries for training and the test data and merge all the summaries. Finally, we evaluate the training and test data. By these functions we are calculating test accuracy and the final test accuracy.
Code:
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%201/Documentation/Screenshots/code1.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%201/Documentation/Screenshots/code3.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%201/Documentation/Screenshots/code5.PNG)

Results:

![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%201/Documentation/Screenshots/result.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%201/Documentation/Screenshots/Graph.png)

Conclusion:
We have implemented logistic regression in this assignment. Logistic regression is used to classify the input whereas linear regression predicts the values continuously. Basically, logistic regression adapts the concept of linear regression's y=w.x+b by transforming vector x and y.
In this logistic regression implementation, the first step is to extract the digits 0's and 1's from the dataset when we process it. Then we create training and the test data sets. Then, we define the graphs and parameters. Then, we implement the logistic regression on the data points. The function which we are using to calculate the loss is tf.nn.softmax_cross_entropy_with_logits. It predicts the probability for each class for decision making. Then we define summaries for training and the test data and merge all the summaries. Finally, we evaluate the training and test data. By these functions we are calculating test accuracy and the final test accuracy.
