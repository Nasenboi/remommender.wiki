## Basics

The remommender recommends songs based on the measured emotional state of the user based on their voice. The web application records the speech of the user via a chosen microphone. In a defined interval (3, 5, or 10 seconds) the speech snippets are being sent to the backend server. After  receiving the audio file, a machine learning model estimates the emotional state of the user using three dimensions: arousal, valence and dominance. The valence and the arousal values are being compared with all songs at hand, and the song with the closest values is being chosen as the next recommendation. Additionally the intensity of the mood change is being measured using a custom algorithm. This means that the backend server does not only return a song recommendation that should be played next, but also a floating point value of the likeliness that a new song should be played.

### Speech to Emotion values

The model class used for the emotion estimation from speech is called SERProcessor (Speech Emotion Recognition Processor. The class is based on a [pre trained model by audeering](https://huggingface.co/audeering/wav2vec2-large-robust-12-ft-emotion-msp-dim). The SERProcessors logic is also mostly inherited from the models page.

Briefly, the SER model uses the raw audio input, which is normalized and processed by a convolutional feature encoder (CNN). These features are then passed through a transformer encoder to capture long-range dependencies in the speech signal. The output from the final transformer layer is averaged over time via global average pooling. This pooled representation is fed into a small feed-forward network (a hidden layer followed by an output layer) to predict emotional dimensions — arousal, dominance, and valence.
[Source and additional informations](https://arxiv.org/pdf/2203.07378).

### Song Switch Probability

This algorithm calculates how likely it is, that a song should be changed. When the mood of the user stays the same, the song should be less likely to change. This way the current song keeps playing during one, or more speech intervals. Otherwise, if the user has a sudden change in emotion, the recommended song should be more likely to change as well. The algorithm consists of a total of three functions: _update\_samples_, _get\_slope\_probability_, and _\_get\_welford\_values_.

Each user has a session, this session is being used to track the last 10 emotion values and old mean values, among other things. The _update\_samples_ function updates the users session data. Using the session data the Welford values are being calculated (_\_get\_welford\_values_) for each speech iteration. The result is are three values for each emotion dimension: mean, population variance and sample variance. For the algorithm at hand only the mean values are being used. The formula for the algorithm is as follows:

Input Variables
* mean = $(\mu_v, \mu_a)$ (current mean vector):
* old_mean = $(\mu_v^{\text{old}}, \mu_a^{\text{old}})$ (previous mean vector)
* valence_weight = $w_v$ (weight for valence component)
* arousal_weight = $w_a$ (weight for arousal component)
* SLOPE_DETECTOR_THRESHOLD = $T$ (threshold parameter)
* SLOPE_DETECTOR_GAIN = $G$ (gain parameter)

1. $\delta = w_v ⋅ |\mu_v - \mu_v^{\text{old}}| + w_a ⋅ |\mu_a - \mu_a^{\text{old}}|$
2. $\text{slope-probablity}_\text{raw} = \tanh((\delta-T) ⋅ G)$
3. $\text{slope-probablity}=min(max(\text{slope-probablity}_\text{raw}​,0),1.0)$

### Song recommendation

The recommended song should match the emotional state of the user. Every song in the database has emotion values (arousal, valuence) attached to it. To get the most fitting songs, a nearest neighbor search is being executed. Besides the two emotion dimensions, additional filters can be added by the user, like the genre, or the tempo in BPM.
Lastly all previously played songs, stored via the session data, are dropped from the song list as well.

The user will receive the most fitting song that has not been played yet.

## Decision Making Process

The user will never have to manually play or choose a song. But they can choose how the next song is being chosen.

Firstly they can choose, which emotional dimension should be more important for the song switching probability. They can also adjust the song switching threshold when a song should be switched, if it should be more often to be more reactive, or not, so songs get played for a longer amount of time, or even until they conclude.

Secondly the user can choose the general direction of the songs that should be played like the genre. If the user does not like the any song that is being recommended, they can always view the available songs at hand and upload additional songs to their liking.


  