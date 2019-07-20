While it would have been totally possible to go with a supervised learning route, for the nature of this totally randomized "play area", I decided to go with unsupervised.

# The structure of the NN(Neural Network)
* Since this is a pretty simple project/challenge, there was no need to go overboard, so I chose a simple fully connected feed forward NN.
* ## The input layer
  * The input layer consists of 3 neurons.
  * These represent the distance the AI can see(distance of closest cube or if there's none then a much higher number than the furthest possible distance a cube can be) in the row it's in and the 2 adjacent rows (The wall gives a 0).
  * ![The input scan](https://media.githubusercontent.com/media/Yazurai/NeoRunner/master/Images/Input%20description.png)
* ## The hidden layer
  * The hidden layer consists of 3 neurons.
  * While the scope of the challenge wouldn't necessarily require intermediate layers, but for the sake of practice I decided to include one.
* ## The output layer
  * The output layer consists of 3 neurons.
  * It would be possible to have only 1 (or 2) but since there are 3 course of action(move up, stay, move down) I thought keeping the 3/layer that was the previous would be fine.

# The learning technique
* As I have already mentioned in the beginning, I decided to go with an unsupervised learning route. For this, I needed a way to keep track how well the individual AIs were performing.
