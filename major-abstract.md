Wavenet, deep neural network for audio generation

Neural networks are statistical models inspired by human brain structure.
Similar to neurons, the basic element of ANN(artificial neural network) called
node, will fire when certain threshold is reached. These models can be thought
as a fully connected graph, where each node is connected to every node in adjacent
layer(horizontal rows in graph theory). In real life they are used in variety of
applications ranging from image processing and classification, speech recognition,
recommendation system, signal classification, BCI, EEG analysis and so on.

A simple neural network has an input and output layer which are fully interconnected.
When layers are added in between the input and output, called the hidden layers, such
models are termed as deep neural network. These models require high computational power
as well as huge amount of data, however in recent years deep models have achieved
state-of-the-art performance in classification, predication systems.

Wavenet, a deep neural network model for generating raw audio waveforms, was introduced
recently. The model used is fully probabilistic and autoregressive, where each audio
sample is estimated based on previous samples. Instead of a fully interconnected network,
Wavenet uses casual convolution network, which results in faster computation. Casual
CNN, in very simple terms can be interpreted as; training only being dependent on past
values i.e, t-1, t-2...t-n.

A very promising application of wavenet is TTS(text-to-speech). It has been shown to
generate a very natural sounding voice, being rated more than traditional TTS systems
by listeners. One of the biggest advantage over traditional TTS is that deep learning
model extract the best features to be used, automatically. A person does not have to
spend months to find the features manually, which reduces the cost, time, infrastructure
of a software considerably.
