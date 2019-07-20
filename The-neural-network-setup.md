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

### **The whole NN**
![](https://media.githubusercontent.com/media/Yazurai/NeoRunner/master/Images/NN%20structure.png)

***

# The learning technique
* # Unsupervised learning
  * As I have already mentioned in the beginning, I decided to go with an unsupervised learning route. For this, I needed a way to keep track how well the individual AIs were performing.
  * Every turn, we add the distance of the closest cube in front of the AI to the fitness meter. I didn't want to take the average, because that wouldn't be able to really differentiate between an AI that died right away and one that lived for 10 mins.
* # Evolving
  * Each generation had 250 AIs
  * After each gen, I took the top 50% and then 100% "crossbred" 50% of the new generation). Meaning that for every neuron, it copied one of the 30-40& of top AIs from the previous gen. The chances of which one was weighted by their fitness. 
  * Then for the another 25% of the new generation, they are generated as progressively less and less "crossbreeding", with the neurons not "crossbred" are given random weights and biases.
  * For the remaining 25%, they are completely fresh random DNAs.
  * This way, we get the best of both worlds. If there's a good AI then we will make sure not to lose it's DNA, but at the same time also introduce new random DNA to keep up a good diversity. As well as increasing the chances of not falling too deep into a local minimum and over-training.
