**Pre-Existing software**

In order to generate a sequence of sentences, a LSTM will be implemented. As recommended in the online magazine “Towards Data Science”, the Keras software will be used. This tool is an extension of tensorflow and introduces a user- friendly interface.

**Long Short Term Memory Model (LSTM)**

The LSTM is an extension of the classical Recurrent Neural Network (RNN) architecture. It is better at both storing and accessing information. This memory allows it to generate sequences that capture long-range relationships between tokens in the training data.  

Given a history of tokens \(w_{0},...,w_{k}\), a word embedding E and a set of weights \(\phi\), the LSTM calculates \(P(w_{k+1})\) 

\[P(w_{k+1}|w_{0},...,w_{k},E,\phi) \] 

Inputs are passed through a hidden memory layer - this layer contains input gates, output gates, forget gates and memory cell. These gates and cells regulate the flow of information from one node to another and allow the LSTM to learn more complex relationships than the standard RNN. 


**Text Generation with a LSTM**


The general notion behind the text generation with any RNN is based on taking a sequence from the available data and learning the token, which occurs directly after said sequence. That is to calculate the probability that each token (i.e. in the first approach a word and in the latter a character) from the vocabulary follows.

After training the neural network on various sequences of the data, the text generation is given a seed sequence. The neural network predicts the next token following the seed and adds to the end of it, whilst the first seed element is deleted.  Thus the seed sequence iterates through the generated text, creating an arbitrarily long sequence.