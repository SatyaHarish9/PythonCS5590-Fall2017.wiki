Lab 2
Introduction

CNN are class of machine learning used in analyzing images . CNN are inspired from human biological network which in which neurons are organised to support human functioning .they have multiple perceptrons and requires minimal preprocessing .

Objective

We are asked to implement text classification using the CNN model , Data and Preprocessing : Classify Kaggle San Francisco Crime Description

Project: Classify Kaggle San Francisco Crime Description

Highlights:

This is a multi-class text classification (sentence classification) problem. The goal of this project is to classify Kaggle San Francisco Crime Description into 39 classes. This model was built with CNN, RNN (LSTM and GRU) and Word Embeddings on Tensorflow. Data: Kaggle San Francisco Crime

Examples:

Descript Category GRAND THEFT FROM LOCKED AUTO LARCENY/THEFT POSSESSION OF NARCOTICS PARAPHERNALIA DRUG/NARCOTIC AIDED CASE, MENTAL DISTURBED NON-CRIMINAL AGGRAVATED ASSAULT WITH BODILY FORCE ASSAULT ATTEMPTED ROBBERY ON THE STREET WITH A GUN ROBBERY Train:

Command: python3 train.py train_data.file train_parameters.json Example: python3 train.py ./data/train.csv.zip ./training_config.json Predict:

Command: python3 predict.py ./trained_results_dir/ new_data.csv Example: python3 predict.py ./trained_results_1478563595/ ./data/small_samples.csv


Implementation

To allow various hyperparameter configurations we put our code into a TextCNN class, generating the model graph in the init function TextCNN class provides the code to generate model graph and it also allows hyperparameter configuration . We have arguments like , sequence_length , vocab_size , num_classes, filter_sizes etc tf.placeholder provides placeholder variable and is feeded to the network when we execute it at test or train time . The embedding layer helps in mapping the vocabulary words indices to the dimensional representation vectors After this the convolution layers are processed using max pooling We generated predictions by doing a matrix mulitplicaiton of vector which under gone max pooling and then pick class with maximum score . We can generate the loss fuction using this scores . loss should be minimized After we instantiate the TextCNN model all the operations/variables defined will be placed into the default session . TensorFlow has a concept of a summaries, which allow you to keep track of and visualize various quantities during training and evaluation. 

![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%202/Documentation/scere.png)

Results:
![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%202/Documentation/Screen%20Shot2.png)

![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%202/Documentation/Screen%20Shot3.png)

![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%202/Documentation/Result1.png)

![](https://github.com/SatyaHarish9/PythonCS5590-Fall2017/blob/master/Deep%20Learning%20Lab%20Assignment%202/Documentation/Result2.png)