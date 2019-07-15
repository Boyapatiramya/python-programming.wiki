### Deep Learning ICP 3
*Task-1*
In the code provided there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run
We provided input dimensions as 2000 and changed the activation function to softmax as it is multiclass classification.
<br>
In the task1, i have given the input dimension as 2000 because the input file has 2000 words and changed the activation function from sigmoid to "softmax" as it is a mutli-class classification. And the number of output dense layers is remained 3, as the output can be either positive, negative or neutral. Below is the output of task 1 and we can see that the accuracy is increased. 
Below is the screenshot of output of Task-1
![](https://github.com/Boyapatiramya/python-programming/blob/master/DeepLearning_Lesson3/task1.png?raw=true)

*Task-2*
Add embedding layer to the model, did you experience any improvement?
<br>

After adding the embedded layer and flatten, the accurancy is slightly increased which can be encountered below.

![](https://github.com/Boyapatiramya/python-programming/blob/master/DeepLearning_Lesson3/task2.png?raw=true)

*Task-3*
Apply the code on 20_newsgroup data set
<br>
In this task3, i have imported the dataset rather than reading the file. In the dense layer since they are 20 categorical classes, so the output for the last dense layer is given as 20

![](https://github.com/Boyapatiramya/python-programming/blob/master/DeepLearning_Lesson3/task3.png?raw=true)

*Bonus*

Plot the loss and accuracy using history object

Below is the output of loss and accuracy using history object.
![](https://github.com/Boyapatiramya/python-programming/blob/master/DeepLearning_Lesson3/bonus.png?raw=true)

