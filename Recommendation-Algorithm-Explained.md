## Basics

The remommender recommends songs based on the measured emotional state of the user based on their voice. The web application records the speech of the user via a chosen microphone. In a defined interval (3, 5, or 10 seconds) the speech snippets are being sent to the backend server. After  receiving the audio file, a machine learning model estimates the emotional state of the user using three dimensions: arousal, valence and dominance. The valence and the arousal values are being compared with all songs at hand, and the song with the closest values is being chosen as the next recommendation. Additionally the intensity of the mood change is being measured using a custom algorithm based on welford values. This means that the backend server does not only return a song recommendation that should be played next, but also a floating point value of the likeliness that a new song should be played.

### Speech to Emotion values

The model class used for the emotion estimation from speech is called SERProcessor (Speech Emotion Recognition Processor. The class is based on a [pre trained model by audeering](https://huggingface.co/audeering/wav2vec2-large-robust-12-ft-emotion-msp-dim). The SERProcessors logic is also mostly inherited from the models page.

Briefly, fhe SER model begins with raw audio input, which is normalized and processed by a convolutional feature encoder (CNN). These features are then passed through a transformer encoder to capture long-range dependencies in the speech signal. The output from the final transformer layer is averaged over time via global average pooling. This pooled representation is fed into a small feed-forward network (a hidden layer followed by an output layer) to predict emotional dimensions — arousal, dominance, and valence.
[Source and additional informations](https://arxiv.org/pdf/2203.07378)

### Song Switch Probablitly

### Decision Making Process

  