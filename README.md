# Transformer-Architecture-From-Scratch
I build it from scratch, so that everyone can understand this complex architecture this is the architecture that mordan LLM follow for your refreace you can cheak (attention all we need) paper 2017link:-https://arxiv.org/pdf/1706.03762
important things that you have to follow:
1) what is Embedding
2) positional encoding
3) self attention mechanisam
4) mask-attention mechanisam
5) cross attention mechanisam
Deep knowledge:
1)In traning process why we scale sqrt(dk) formula use here Var(y)=a^2 Var(x)
2)How FeedForwarNeuralNetwork help the traning and why we use GELU activation funtion over ReLU
3)why we use Add&Norm layer(x-mean)/sqrt(std+epsilon)
 **This model have less accuracy if we run it by 400 or 500 epochs then it will be perform better 
 for more information :-https://github.com/subrata65/Transformer-Architecture-From-Scratch/blob/main/A%20Detail%20Discussion%20on%20Transformer%202.pdf
