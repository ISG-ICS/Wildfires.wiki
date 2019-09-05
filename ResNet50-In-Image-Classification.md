# [ResNet50](https://en.wikipedia.org/wiki/Residual_neural_network) (50 Layer Residual neural network)
## Summary
One of the implementation of image classification is using ResNet50 to produce a binary classification. Here is a nice [visualization of Resnet50](http://ethereon.github.io/netscope/#/gist/db945b393d40bfa26006). We follow the basic structure and the final result gives a percentage of two classes, representing "positive wildfire" or "negative wildfire".

## Data Preparation
Use the previous labeled binary data(700 images per class) to train the model.<br/> 
Pre-processing steps include normalization, random rotation and random crops.<br/>

## Training Setup
Loss function: Cross Entropy Loss function<br/>
Optimizer: RMSprop<br/>
number of epochs: 1 (default: 5)<br/>

## Testing and Result

## Training Process
    # train model, parameters are path of training dataset and validation dataset

    # Instructions on making image dataset:
    #   To create training dataset and validation dataset for tweet images, first make a directory named image_dataset
    #   in ROOTDIR/data/ ,within ROOTDIR/data/image_dataset, make 2 directories named train and val, then in both train
    #   and val, make 2 directories called "wildfire" and "not-wildfire", put images into them respectively.
    # Example(numbers below are for example, the more images the better):
    #   put 400 wildfire images into ROOTDIR/data/image_dataset/train/wildfire
    #   put 400 not wildfire images into ROOTDIR/data/image_dataset/train/not-wildfire
    #   put another 100 wildfire images into ROOTDIR/data/image_dataset/val/wildfire
    #   put another 100 not wildfire images into ROOTDIR/data/image_dataset/val/not-wildfire