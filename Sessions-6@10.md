# Session 6
## Course content
Review of the advancements in the _project_ made by participants, due to the complications aroused, several recommendations focused on: 
 - Data load
 - Data pipeline preparation 
 - Neural Network __keras__ _Sequential()_ explanation

## Homework
Sources for help if feeling lost:
 - https://www.learnopencv.com/image-classification-using-convolutional-neural-networks-in-keras/ 
 - https://medium.com/nybles/create-your-first-image-recognition-classifier-using-cnn-keras-and-tensorflow-backend-6eaab98d14dd 

Techniques recommended to implement, for next session:
 - Data augmentation

-----
# Session 7
## Course content
As we have seen during this session, starting the data pipeline for DL, specifically CV problems is not as straight forward as for a tabular ML problem. So don't discourage yourself...  

Any way I recommend to have for next session, at least: 
- A grasp of the dataset
- A robust file loading pipeline, [flow_from_directory](https://keras.io/preprocessing/image/)
- Also to start exploring the "Data augmentation" option, just by knowing what they are, look "ImageDataGenerator class", read the "Arguments", link [here](https://keras.io/preprocessing/image/)

## Homework
Continue the __plant seedings classification__ challenge, it will be extended for a _couple of sessions_.

-----
# Session 8
## Course content
During this session, a practical approach has been taken, correcting the doubts that arose:
- **fit_generator**: in [documentation](https://keras.io/models/sequential/), it states that the parameter __steps_per_epoch__
   - Integer. Total number of steps (batches of samples) to yield from generator before declaring one epoch finished and starting the next epoch.
  
Though if we have used as __image preprocessor__ the option of _flow_, we will generate as many steps as informed on the parameter __steps_per_epoch__. Being the resulting _train dataset_ of __batch_size__ * __steps_per_epoch__; see also _[image preprocessing](https://keras.io/preprocessing/image/)_


## Homework
Delivery of the __plant seedings classification__ challenge! Try to do you best and explore the possibilities that _transfer learning_ opens.
For guidance on how to start implementing it, please refer to this: _[tutorial_1](https://towardsdatascience.com/keras-transfer-learning-for-beginners-6c9b8b7143e)_ and _[tutorial_2](https://medium.com/@14prakash/transfer-learning-using-keras-d804b2e04ef8)_
