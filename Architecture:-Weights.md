Since July, 12 (rev 010c1e205b40452af70fe883a15d45af051d1a48) we use new weights internal architecture.

In two words: our weights (self.varWeights) is list of dictionary.

In details:
Initially: self.varWeights = []

For each layer we create a dictionary, where key - represents its symbolic name:
D = dict()
D['w'] - network's weight, matrix
D['b'] - network's bias, vector

After layer's weights were inited:
self.varWeights.append(D)

That's all.

So if you need an access to particular bias or weight you need to know layer's number and weight's symbolic name:

W = self.varWeights[layerNumber][symbolic name]