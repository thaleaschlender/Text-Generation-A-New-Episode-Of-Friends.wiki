**Data set**

The data set used is the scripts from Friends (TV Series 1994 - 2004). This data set was chosen because of its conversational style and the fact that most characters have their own unique linguistic characteristics that allow for easy verification that the text generated is subjectively similar to the actual script.

The data is human transcribed by various authors and there is an element of human error in the data. When the data is initially scraped from the site, all unicode characters as well some html commands are removed from the data. 

Contrary to models with different purposes such as sentiment analysis the stop words and punctuation are not removed from the data set because these are needed in order for the model to make grammatical and syntactical sense. The only cleaning done on the data before the model is trained is that spaces and commas between numbers are removed so that the number is treated as a single token. 

**Model Initialization**
A LSTM neural network consisting of a single LSTM layer, one or two hidden layers and an output layer is initilalised. The exact number of nodes in each depends on the seed size (i.e. the length of the sequence n, for which n+1 is predicted), and the size of the vocabulary (which will be the exact number of nodes in the output layer). The activation function in the output layer is softmax.

**Training the Model**
The data yields sequences of seed size as input vector x and the token following the sequence as a one hot encoded output vector y. Each token in the data is encoded as their index in the vocabulary. 
The model is then fitted on this training data.

To train the neural network a stochastic gradient descent is used. This optimization method improves the gradient descent by randomly sampling the training data to include in the current batch, which then evaluate the loss function. The batch size used in our training data is 60 indicating that every update is based on 60 random samples within an epoch.


As mentioned in methodology, the neural network predicts the probability of the next token being each single element in the vocabulary. Thus, the loss function used to evaluate the gradient descent is the categorical cross-entropy, which reflects that the task can be seen as a multi-class classification task.

During training the models, it can be observed that the improvement in the loss function slows relatively quickly. It is therefore recommended to add a learning rate decay, ensuring that, with more epochs, the gradient descent uses a smaller learning rate (and the steps approaching the local optimum become smaller). The learning rate used has a value of 0.01 with a decay 1e-6 per epoch.

**Post Processing**

In order to refine the results achieved from the network a simple post processing procedure was implemented. Based on the Beam Search, the text generator does not simply choose to generate the token with the highest probability of occuring next, but instead enters a small search. This takes the five most probable words, which each expand a copy of the seed. It then calculates the probability of the five most probable words on each seed. Subsequently, it takes the most probable overall path, of which the first token is then chosen to be generated. 
 

**Evaluation method**
In contrast to other tasks in natural language processing, text generation does not have a test set. This makes judging the produced text difficult, since there is no correct solution to compare with. Although automated metrics exist, the evaluation method will rely on human quality judgment in order to assess the grammar, sentiment and context on the generated sequences.