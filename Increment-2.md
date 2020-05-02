# Python and Deep Learning Programming -CSEE 5590 0001 Spring 2020

![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/umkc.jpeg)


## Project Report Increment 1

## Team Members:
Team Id - 1
* Sai Harshavardhan Maddula(class Id: 15 )                                                                             
* Venkata Sri Rohita Goparaju(class Id: 27)
* Divya Reddy Bandari(class Id: 7)
* Sai Srinivas Vidiyala(class Id: 17)


# Plant Seedlings Classification
### (Determine the species of a seedling from an image)
https://github.com/hvbilla/Python-Deep-Learning-/tree/master/project | https://youtu.be/4RYTt2Ms7ho
## Approach: 
In this project we are differentiating the weed from the crop seedling. For Image processing we have selected the CNN approach. CNN plays vital role in image classification provides decent results. The convolutional neural network (CNN) is a class of deep learning neural networks. CNNs represent a huge breakthrough in image recognition. They’re most commonly used to analyze visual imagery and are frequently working behind the scenes in image classification. 

**A classic CNN architecture would look something like this:**

**Input ->Convolution ->ReLU ->Convolution ->ReLU ->Pooling ->**
**ReLU ->Convolution ->ReLU ->Pooling ->Fully Connected**

CNN is a feed forward neural network that is generally used for Image recognition and object classification. Image classification is the process of taking an input (like a picture) and outputting a class (like “cat”) or a probability that the input is a particular class (“there’s a 90% probability that this input is a cat”). You can look at a picture and know that you’re looking at a terrible shot of your own face by convolutional neural network.

### Convolutional Neural Network:

* starts with an input image
* applies many different filters to it to create a feature map
* applies a ReLU function to increase non-linearity
* applies a pooling layer to each feature map
* flattens the pooled images into one long vector.
* inputs the vector into a fully connected artificial neural network.
* processes the features through the network. The final fully connected layer provides the “voting” of the classes that we’re after.
* trains through forward propagation and backpropagation for many, many epochs. This repeats until we have a well-defined neural network with trained weights and feature detectors.

## Data Description:

The dataset has about 4750 labeled images (1.73GB) showing plants of 12 different types. The goal is to classify correctly the species shown on the 794 images (91MB) of the test set. All images are quadratic but vary in size. We are provided with a training set and a test set of images of plant seedlings at various stages of grown. Each image has a filename that is its unique id. The dataset comprises 12 plant species. The goal of the competition is to create a classifier capable of determining a plant's species from a photo. The list of species is as follows:

* Black-grass
* Charlock
* Cleavers
* Common Chickweed
* Common wheat
* Fat Hen
* Loose Silky-bent
* Maize
* Scentless Mayweed
* Shepherds Purse
* Small-flowered Cranesbill
* Sugar beet

![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/Data%20Set%20Description.JPG)

## Dataset Description:

* train.csv - the training set, with plant species organized by folder
* test.csv - the test set, you need to predict the species of each image
* sample_submission.csv - a sample submission file in the correct format

## Technical Stack:

* Pycharm
* Python 3.8
* cv2
* glob
* numpy
* matplotlib
* math
* pandas

## System Architecture:

![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/Flow.png)

# Project Implementation:

## Step :1 Data Extraction:

Data extraction is the first step of the project. As part of it, we need to import cv2, glob: which is used to retrieve the files matches with the specified pattern, numpy, matplotlib and pandas.



![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/images%20import%20.png)



We are assigning 70 to scale variable and this variable is used to call all the pictures in our library to 70 pixels. All the images which end with .png extension are accredit to the path variable. We are retrieving all the images in the specified pattern in using glob function. Total count of the files will be assigned to the num. 
All the images are resized using the loop function and assigned to the train dictionary. 
Similarly, we are assigning all the labels of the images to the train label.



![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/sample%20output1.png)



## Step :2 Cleaning Data:

As a part of cleaning the data. We need to separate the subject from background. Since all the photos of our plants in green color, we are creating a mask to remove the background part of the image.

![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/HSV.png)






## Code

![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/cleaning%201.png)




### Output:

![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/cleaning%20step1.png)



**Cleaning the data is done in these five steps:**
* Blurring the input image. 
* Converting the RGB image into HSV (hue, saturation and value). Since it is easier to represent a color range than in RGB 
* color space. 
* Creating a mask with the green range. 
* Creating a Boolean mask

### Output:


![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/sample%20output.png)















![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/six%20steps.png)















![](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20Increment1/Screenshots/without%20background.png)














### Step 3: Normalize input:
Now, we are setting the values of input from [0...255] to [0...1] (RGB color-space encode colors with numbers [0...255]). 
Convolution Neural Networks will train faster if we use [0...1] input

### Code: 
![Screen Shot 2020-04-27 at 6 03 21 PM](https://user-images.githubusercontent.com/22722926/80444596-a7a25000-88d7-11ea-9f11-826369cf3a16.png)

### Categorizing labels:
Now we have encoded image labels. 
Labels are 12 string names, so we could create classes array with this names, for example ['Black-grass' 'Charlock' 'Cleavers' 'Common Chickweed' 'Common wheat' 'Fat Hen' 'Loose Silky-bent' 'Maize' 'Scentless Mayweed' 'Shepherds Purse' 'Small-flowered Cranesbill' 'Sugar beet'] and encode every label by position in this array. For example 'Charlock' -> [0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0].

We need to encode all labels in this way.

### Code:
![Screen Shot 2020-04-27 at 5 58 17 PM](https://user-images.githubusercontent.com/22722926/80444576-a40ec900-88d7-11ea-8f85-292179a50de1.png)

### Output:
![Screen Shot 2020-04-27 at 5 58 26 PM](https://user-images.githubusercontent.com/22722926/80444581-a4a75f80-88d7-11ea-8bac-e9241933b011.png)
As we can see, we have different counts of images of different species. So, data is unbalanced

### Step 4: Model
**Split Dataset:** Split data on training and validation set. 10% of data became the validation set

Our data is unbalanced, so for avoid inaccurate evaluation of model set stratify=clearTrainLabel

![Screen Shot 2020-04-27 at 5 58 43 PM](https://user-images.githubusercontent.com/22722926/80444582-a53ff600-88d7-11ea-9c6f-e851aaf56e68.png)

**Data generator:**
To avoid overfitting we have created image generator which will randomly rotate, zoom, shift and flip image during the fitting of the model.

* Set random rotation from 0 to 180 degrees
* Set random zoom at 0.1
* Set random shifting at 0.1
* Set horizontal and vertical flips

![Screen Shot 2020-04-27 at 5 58 56 PM](https://user-images.githubusercontent.com/22722926/80444585-a5d88c80-88d7-11ea-9325-957f96c329ca.png)

**Create model**
For creation model we used _Keras_ Sequential.

We have created model with six convolutional layers and three fully-connected layers in the end. First two convolutional layers have 64 filters, next 128 filters and the last two layers have 256 filters. After each pair of convolution layers model have max pooling layer. Also, to reduce overfitting after each pair of convolution layers we use dropout layer (10% between convolutional layers and 50% between fully connect layers) and between each layer we use batch normalization layer.

In the end we used three fully-connected layers for classifying. In the last layer the neural net outputs distribution of probability for each of 12 classes.

### Code:
![Screen Shot 2020-04-27 at 10 58 23 PM](https://user-images.githubusercontent.com/22722926/80445845-dc63d680-88da-11ea-86db-ca541f5a88d1.png)


### Output:
![Screen Shot 2020-04-27 at 10 58 42 PM](https://user-images.githubusercontent.com/22722926/80445853-e08ff400-88da-11ea-95a6-2d88ca1fc721.png)

### Fit model:
Here we'll train our model. Firstly, we set several callbacks. 
Callback reduce model learning rate. With high learning rate model quicker is the convergence, however with high learning rate the model could fall into a local minimum. So, we will decrease the learning rate at the process of fitting. We will reduce learning rate if the accuracy is not improved after for three epoch. Other two callbacks save best and last weights of model.

We won't train model on kaggle kernel, because it is too long process, so i comment the lines of code with fitting.

### Code:
![Screen Shot 2020-04-27 at 6 00 18 PM](https://user-images.githubusercontent.com/22722926/80444586-a5d88c80-88d7-11ea-83c0-a890b4c274e3.png)

### Evaluate model
Load model from file
Here we load the weights of best-fitting model from file (we used dataset with weights of model, which we trained earlier). Also we loaded data from Data.npz training and validation data sets, on which model was fitting for evaluating the model accuracy.

### Code:
![Screen Shot 2020-04-27 at 6 00 34 PM](https://user-images.githubusercontent.com/22722926/80444587-a6712300-88d7-11ea-9ddf-e4ccdd1a8e3d.png)

### Output:
![Screen Shot 2020-04-27 at 6 01 22 PM](https://user-images.githubusercontent.com/22722926/80444588-a6712300-88d7-11ea-801e-91b1f49ba066.png)

### Confusion matrix: 
We have made the confusion matrix in order to see whether the predicted results and the actual results are same or not. The rows have the actual values and the columns are where we have the predicted results

### Code:
![Screen Shot 2020-04-27 at 6 01 37 PM](https://user-images.githubusercontent.com/22722926/80444589-a6712300-88d7-11ea-97f4-7f0da629030e.png)

### Output:
![Screen Shot 2020-04-27 at 6 01 46 PM](https://user-images.githubusercontent.com/22722926/80444590-a709b980-88d7-11ea-9437-289a0a2b8f2a.png)

### Get results:
And finally we get the result of prediction on test data.

### Code:
![Screen Shot 2020-04-27 at 6 02 00 PM](https://user-images.githubusercontent.com/22722926/80444591-a709b980-88d7-11ea-9991-017c7cccfc14.png)

### Output:
![Screen Shot 2020-04-27 at 6 02 10 PM](https://user-images.githubusercontent.com/22722926/80444592-a709b980-88d7-11ea-84e7-7bcba328b97f.png)


![Screen Shot 2020-04-27 at 6 02 17 PM](https://user-images.githubusercontent.com/22722926/80444593-a7a25000-88d7-11ea-936d-3ad35850be6f.png)

### Sample output:
The results of some samples are printed out

### Code:
![Screen Shot 2020-04-27 at 6 02 25 PM](https://user-images.githubusercontent.com/22722926/80444594-a7a25000-88d7-11ea-874b-b74171cb8ba0.png)

### Output:
![Screen Shot 2020-04-27 at 6 02 30 PM](https://user-images.githubusercontent.com/22722926/80444595-a7a25000-88d7-11ea-93d4-faeec61405dd.png)


### Application:
We have started on doing the application for our end product. It will be developed more in future increment.

### Code:

![Code](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20increment2/Screenshots/Code.png)

### Login:

![Login](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20increment2/Screenshots/Login.png)

### Registration:

![Registration](https://github.com/hvbilla/Python-Deep-Learning-/blob/master/project/Project%20increment2/Screenshots/Register.png)

## Team Contribution:
* Sai Harshavardhan Maddula	: 25%
* Venkata Sri Rohita Goparaju	: 25%
* Divya Reddy Bandari		: 25%
* Sai Srinivas Vidiyala		: 25%

**Github link:** https://github.com/hvbilla/Python-Deep-Learning-/wiki

**You Tube link** :https://youtu.be/Px7QC5EqQWc

## Conclusion:
This phase of the project helped us create a basic idea on how to read and clean the data, how to do image classification, approaches and techniques that help us in gaining better results for our outputs.










