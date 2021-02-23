## CNNs-
	* Convolutional neural networks are neural networks for image recognition and computer vision
	* The two main layers in a CNN include the convolutional layer, in which the image is broken up 
          into features by analyzing a few pixels at a time. The second layer is where the output of the 
          first layer is convoluted or is pooled and it and then the predictions on the best label is made 
	* Convolution neural network vs. fully connected
		>  Convolutional neural networks are not the same thing as a fully connected neural network 
                   where all the neurons from the first layer also connect to the second layer. This would be
                   inefficient for analyzing images with hundreds of thousands of pixels.
		> Instead, what a convolutional neural network does is that it analyzes the key features that 
                 make up the image as a whole. 
		> The convolutional layer is the filter that passes over the image scanning of few pixels at the time at a time
		> The pooling or downsampling layer is where the scanned  layer is reduced or compressed to enable easier processing.
		> The fully connected input layer is where all the previous layers are taken and their flattened into a single vector 
                   that is passed to the next stage.
		> The first fully connected layer applies weights to the input from the flattened layer.
		
