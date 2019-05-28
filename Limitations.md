There are several limitations in both the experiments conducted and the nature of the model. 

The first is that the vocabulary is closed. This means that the generator will never produce truly original content as it will never be able to produce a token that is not in the vocabulary of the training data. It should be noted, however, that the character level encoding has the advantage of being able to generate words outside of the training data. 

Another limitation that exists is that the analysis of the results is purely subjective. 

There are two limitations that occur at a hardware level: The first is that it is not possible to compare the times taken to train the different models as the models were trained on three different computers that all have different hardware capabilities e.g. one computer has 16GB RAM while the other only has 8GB. 

The second limitation is the computing power of the computers in terms of memory capacity of the computer - the models were not able to be trained on the full data set of 228 episodes due to the fact that Python threw a memory error. 

Additionally, while the parameters of an efficient neural network model can be estimated, further refining in that area is infeasible due to the computation time.