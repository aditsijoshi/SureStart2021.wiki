Welcome to the SureStart2021 wiki!

## Day 1: 

So far Aartificial Intelligence and Machine Learning have been buzzwords that I heard but felt like never actually understood. Through this program I hope to clear away that sense of unknown. Doing projects with tangible differences is also very cool to me and the program will therefore assist me in getting to that point. I also hope to get involved in research at University of Washington and this experience should help me convince a CS lab to take me on. On a broader scale, I want to do something at the intersection of CS and the environment and AI ML can be great tool to work on different applications in that space.

## Day 2:

Supervised learning models are trained using a predetermined set of data where the input and output of the are known. Unsupervised learning models find relationships and patterns between the given data without a predetermined input and output. Supervised learning involves a H(x) or hypothesis function and a J(x) or cost funciton (degree of wrongness function). The goal for these functions is to optimize and minimize them.

Skikit Learn independently was created to help make integration for a lot of different tools easier for developers and data scientists. Therefore, its real appeal is its ability to provide that umbrella for NumPy, Pandas or GraphViz. Skikit Learn alone does not really provide the ability to vizualize data without its supporting libraries.

## Day 3:

To start thinking about tensors, a good starting place are vectors. Vectors have a magnitude and a direction. Tensors are mathematical representation that has a magnitude and multiple directions. In machine learning tensors can be like characterized as multi dimensional arrays. Ranks are assigned to tensors and can be used to differentiate scalars, vectors and tensors. In ML data is usually very complicated and requires the multi dimensionality that tensors provide. 

I noticed that to actually get to the point where we can train and neural networks in tensorflow or Keras the data needs to be inspected and the real world meaning of the features we are inspecting needs to be understood to make sense of predictions from ANNs.

## Day 4:

Traditionally, smaller-grid processes such as cloud cover are approximated with parameterizations in our current climate modeling systems. However, imperfections in these parameterizations, especially for clouds, have impeded progress toward more accurate climate predictions for decades. Deep learning can be applied here to accurately predict outcomes despite of cloud cover from local weather grids to improve climate models. Accurate climate models create a considerable impact on the agricultural industry, coastal communities etc.
Deep learning here makes sense because of the vast amounts of areas and different variables that govern the mean surface patterns. These characteristics create vast amount of raw data, which for deep learning models can be used to optimize the performance of the models.
Dataset to be used- https://portal.nccs.nasa.gov/cloudlibrary/
includes 12 atmospheric 3-D parameters (temperature, water vapor, horizontal and vertical velocity, pressure, long-wave and short-wave radiation rates, and five different cloud species, cloud water, rain, cloud ice, snow and graupel, and not limited) and various 2-D parameters (surface rain rate, skin temperature, near-surface wind speed, land characteristics, elevation)

## Day 5:
From the Kaggle Notebook I examined, I understood the basic set up for a data science related project, which consists of unzipping/loading data, using numpy to put it in an array formatted data frame, us tensor flow and matplot lib to intiate validation through epochs and tracking accuracy and optimization of the loss function. For the deep learning part of the sarcasm detetection model, a sequential neural network was used with a last layer of sigmoid activation because the result was of a binary nature. I also learnt about hyper parameters and how arguments are approximately halved for each dense layer, as well as how this relates to overfitting a model to a dataset to the point where the model is memorizing the data instead of learning from it. Overall, inspecting this project gave me a good idea of how deep learning algorithms can be utilized and how I can go about creating a model of my own.

## Day 8:
CNNs or convolutional neural networks are neural networks used for pattern detection like image recognition. the basis of the CNNS are convolutional layers that take in input and pass on output to other layers. A convolutional layer can have a filter, which is like a matrix, which is interpreted as a block of pixels when dealing with images. Patterns are one filter, others can detect circular or squares. Later layers can detect even more sophisticated patterns like dog faces.