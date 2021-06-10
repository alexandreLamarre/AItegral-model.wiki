# The Model

The model in order to have any kind of reasonable accuracy will have to be a deep learning neural network, because straighforward machine learning methods do not have varied and flexible evaluation metrics.

- We will probably need to use a combination of continous regress and classification (potentially using polynomial approximations) to accurately train the neural network. Classifiers also allow users to see multiple outputs and confidence percentage in the output, and can submit feedback on which one of the provided outputs is most accurate or supply their own answer.

- [Symbolic regression](https://en.wikipedia.org/wiki/Symbolic_regression#:~:text=Symbolic%20Regression%20(SR)%20is%20a,starting%20point%20to%20the%20algorithm.) could also be a promising lead.

- This may be a case where [continous graph neural networks](https://arxiv.org/abs/1912.00967) are needed for accuracy. To clarify, continous graph neural networks use dynamical systems to model the nodes of a neural network. This is appropriate since dynamical systems can capture the complexity of chaotic maps. This fact is important because integral symmetries produce chaotic maps.

- [Graph embedding for deep learning](https://towardsdatascience.com/overview-of-deep-learning-on-graph-embeddings-4305c10ad4a4) might also be a promising lead if we can successfully map symbolic expressions as graphs and have them exhibit classifiable properties.

- [Decision tree for graph structured data](http://www.ar.sanken.osaka-u.ac.jp/~motoda/papers/fi05_waro.pdf) may be a potential classifier as we can convert symbolic expressions as graph structured data.
