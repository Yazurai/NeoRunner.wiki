While it would have been totally possible to go with a supervised learning route, for the nature of this totally randomized "play area", I decided to go with unsupervised.

# The structure of the NN(Neural Network)
* Since this is a pretty simple project/challenge, there was no need to go overboard, so I chose a simple fully connected feed forward NN.
* The input
  * The input layer consists of 3 neurons
  * These represent the distance the AI can see(distance of closest cube or if there's none then a much higher number than the furthest possible distance a cube can be) in the row it's in and the 2 adjacent rows (The wall gives a 0)
