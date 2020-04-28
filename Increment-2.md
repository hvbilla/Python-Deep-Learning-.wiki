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













![image1](project/Project increment2/Screenshots/Screen Shot 2020-04-27 at 5.58.26 PM.png)






## Team Contribution:
* Sai Harshavardhan Maddula	: 25%
* Venkata Sri Rohita Goparaju	: 25%
* Divya Reddy Bandari		: 25%
* Sai Srinivas Vidiyala		: 25%

**Github link:** https://github.com/hvbilla/Python-Deep-Learning-/wiki

**You Tube link** :https://youtu.be/4RYTt2Ms7ho

## Conclusion:
This phase of the project helped us create a basic idea on how to read and clean the data, how to do image classification, approaches and techniques that help us in gaining better results for our outputs.










