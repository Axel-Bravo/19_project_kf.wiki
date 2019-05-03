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
For guidance on how to start implementing it, please refer to this: _[tutorial 1](https://towardsdatascience.com/keras-transfer-learning-for-beginners-6c9b8b7143e)_ and _[tutorial 2](https://medium.com/@14prakash/transfer-learning-using-keras-d804b2e04ef8)_


-----
# Session 9
## Course content
During this lesson we have done the final review of the solutions presented by participants, during the correction it was detected the presence of __overfitting__. Techniques used to prevent overfitting:
 - __Architectures techniques__, i.e. techniques that depend on the _selection_ of layers and their properties; are [__dropout__](https://www.tensorflow.org/versions/r2.0/api_docs/python/tf/keras/layers/Dropout) and regularizations [__L1__](https://www.tensorflow.org/versions/r2.0/api_docs/python/tf/keras/regularizers/l1) sparse weigths and [__L2__](https://www.tensorflow.org/versions/r2.0/api_docs/python/tf/keras/regularizers/l2) weights value reduction (for a visual representation of __L2__ effect see [here](https://towardsdatascience.com/preventing-deep-neural-network-from-overfitting-953458db800a)). 
 - __Model techniques__, i.e. techniques that depend not on the architecture, rather on the training process performed to the network; for this case, recommended to use [__early stop__](https://www.tensorflow.org/versions/r2.0/api_docs/python/tf/keras/callbacks/EarlyStopping) and [__reduce learning rate__](https://www.tensorflow.org/versions/r2.0/api_docs/python/tf/keras/callbacks/ReduceLROnPlateau) as `base techniques`. 

## Homework
For next week, starting the __exploratory data analysis__ of our _next challenge_ the `Histopathologic Cancer Detection`, see [here](https://www.kaggle.com/c/histopathologic-cancer-detection). :smiling_imp: 

Additionally, I recommend reading the following [tutorial](https://towardsdatascience.com/gentle-dive-into-math-behind-convolutional-neural-networks-79a07dd44cf9), to __know how do *convolutional layers learn*__.

-----
# Session 10
## Course content
During this course the main goal has been achieved, the exploration, data pipeline creation and initial architecture creation of the [challenge](https://www.kaggle.com/c/histopathologic-cancer-detection). Several doubts have been explained and to mention the different of __Keras_ flows:
* flow_from_directory* : takes images from the directories, with a special structure.
    - category_1
    - category_2
    - category_x
* flow_from_dataframe*: takes images from a directory, with no need of special structure, the category is informed in the _dataframe_.

## Homework
For the next week week, the __goal__ is to _try different architectures_ trying to improve in the __Kaggle leaderboard rank__. It is recommended to start with an initial architecture, and try small modifications over it; the smaller the _better_ to be able to understand the effect of the __modification__. For this is recommended to _write the assumptions_ before constructing the architecture, and after the _conclusions_.