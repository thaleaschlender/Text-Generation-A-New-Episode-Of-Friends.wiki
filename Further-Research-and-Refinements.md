There are several ideas for further research. 

**Embeddings**

The first is to test if using pre-trained embeddings such as the Google pre-trained word2vec embeddings will influence the quality of both the cross-entropy results and the generated text. An advantage of this method is that it will be possible to generate a word that is not in the training data due to its similarity to a word that exists in the training data. 

**Post processing**

A further refinement area to be considered is post processing the results obtained from the neural network. This is advantgeous, because refining the neural network itself is time and cost intensive, whereas simple postprocessing can be very effective as well. 
The proposed beamer search method should be explored further.

Moreover, in the character level encoding a post processing method such as a spell checker could help achieve better results.

**Computational Power**

The last proposed improvement is employing a GPU or cloud service to counter act the large computational and time cost taken to refine and extend parameters of the LSTM.