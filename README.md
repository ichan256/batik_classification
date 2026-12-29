# batik-classification-cnn
Batik Image Classification Using CNN and VGG16

## 1. Project Overview
This project focuses on classifying Indonesian traditional batik patterns using Convolutional Neural Networks (CNN).
The study investigates the effectiveness of data augmentation techniques in improving image classification performance using a pre-trained VGG16 model with fine-tuning.
Eight data augmentation techniques were implemented and evaluated to identify their impact on classification accuracy.

## 2. Research Objectives
The objectives of this research are:
To develop an image classification model for Indonesian batik patterns.
To implement transfer learning using the pre-trained VGG16 architecture.
To evaluate the effectiveness of different data augmentation techniques.
To improve classification accuracy through data augmentation selection.

## 3. Dataset
The dataset consists of 500 batik images divided into five classes.

## 4. Data Augmentation
We implement eight data augmentations, those are rotation, zoom, shear, brightness, width & height shift, random erasing, and channel shift. Data augmentation is a technique used to artificially increase the amount of training data by making more variations in the image to generate a new image.

## 5. Experimental Results
The experimental results demonstrate that selecting appropriate data augmentation techniques improves classification accuracy.

| Experiment                | Accuracy |
|---------------------------|----------|
| Without Data Augmentation |  95.83%  |
| Selected Data Augmentation|  98.96%  |

Accuracy Improvement: 3.13 percentage points

## 6. Conclusion
The accuracy value of batik classification using the VGG16 pre-trained model can be improved by implementing data augmentation. Based on the experiments that have been done, we get the result that data augmentation increases the accuracy of 3.13%, from 95.83% to 98.96%, by combining data augmentation through a selection process.

## 7. Technologies Used
Colab

