1)Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with Linear regression. Some examples are:-Predicting weather-Predicting salary according to age You can also pick dataset of your own.
For this task, I have predicted salary based on experience through linear regression.
Code :
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/linear_regression.PNG)
Results:
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/linear_regression_training.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/linear_regression_test.PNG)

2)Implement Kmeans clustering on customers.csv file provided into five clusters.
K-means clustering is a classification method to predict different categories. I have applied this on customers dataset. We have identified the spending score of customers according to their income and divided them into categories.
Code:
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/kmeans1.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/kmeans2.PNG)
Results:
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/kmeans_output.PNG)

3)SVM classification
It is support vector machine, which is a classification technique.
I have applied this technique on a social network ads dataset.
code:
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Source/svm.py)
Results:
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/SVMtraining.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/SVMtest.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/SVMtrainingrbf.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/SVMtestrbf.PNG)

4) Natural Language Processing techniques.
Input of the project is one text file. Use the simple approach below to summarize a text file:
1.Read the file
2.Remove all the words like “a the ! ? ...” Which does not have meaning using stopwords in NLTK
3.Using Lemmatization, apply lemmatization on the remaining words
4.Using POS, remove all the verbs
5.Calculate the word frequency of the remaining words
6.Choose top five words that has been repeated most
7.Go through the original text that you had in the file
8.Find all the sentences with those most repeated words
9.Extract those sentences and concatenate
10.Enjoy the summarization

Code:
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/nlp1.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/nlp2.PNG)
Results:
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/nlpoutput2.PNG)
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Lab%20Assignment%203/Documentation/Screenshots/nlpoutput3.PNG)
