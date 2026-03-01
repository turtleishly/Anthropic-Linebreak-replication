# Anthropic-Linebreak-replication

My replication of the Anthropic Linebreak paper: 
https://transformer-circuits.pub/2025/linebreaks/index.html#char-count

The main goal of this replication was just to see if the average residual stream activations are truly arranged in a low dimensional spiral. In the model I used (Gemma 2 9B) the first 4 PCs captured more than 80% of the explained variance! (I sampled from layer 16) 
