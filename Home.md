###Abstract
For our major project we plan to generate raw audio waveforms, specifically
for generating text-to-speech by training our deep neural network with
real samples of audio. It has been shown**[1]**, to produce state-of-the-art
performance with human listeners rating it more natural than any other
TTS model.

The model used is fully probabilistic and autoregressive, where each audio
sample is estimated based on previous samples.
Deep learning architecture is based on PixelCNN(convolution neural network)**[2]**
which reduces the interconnection between neurons.

###References
[1] https://storage.googleapis.com/deepmind-media/pixie/us-english/wavenet-1.wav

[2] PixelCNN http://arxiv.org/abs/1606.05328
