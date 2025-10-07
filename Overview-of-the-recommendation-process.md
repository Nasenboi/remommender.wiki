## Challenges
The concept of this application (an application for recommending music based on emotion observed in real-time speech) poses two significant challenges:
1. The retrieval of the emotion within real-time speech
2. The translation of the retrieved data into a song recommendation
Thus, there are two main components of the application: one component to derive emotions from speech, and one component to transform the data into a song recommendation.

### Design considerations
Several methods can be applied to derive information from speech which can be used to influence a song recommendation. We discussed using features such as speaking rate and loudness, but we ultimately decided on an ML-based Speech Emotion Recognition (SER) approach using existing machine learning models. Using these models provides us with a standardized "measurement" of emotion based on the [PAD emotional state model](https://en.wikipedia.org/wiki/PAD_emotional_state_model) (arousal, dominance, valence), eliminating the need to interpret basic features for deriving emotion information ourselves. This reduced development complexity significantly and therefore allowed us to save time, which is crucial when tackling a complex project like this. 

For song recommendations, we decided on using an existing recommendation model / algorithm developed previously at the [University of Applied Sciences, Düsseldorf](http://hs-duesseldorf.de/). The recommender calculates an arousal and a valence value for each song, allowing us to map the SER values directly to these features. This approach again reduced complexity significantly.

#### The real-time issue
Because music has to be recommended quickly enough to match the speaker's current emotion while they are talking, we needed a near real time solution for deriving emotion from speech. There are several papers looking into this subject, for example:

* [Real-Time Speech Emotion and Sentiment Recognition for Interactive Dialogue Systems](https://aclanthology.org/D16-1110/) (Bertero et al., _EMNLP_ 2016)
* [Human-Computer Interaction with a Real-Time Speech Emotion Recognition with Ensembling Techniques 1D Convolution Neural Network and Attention](https://doi.org/10.3390/s23031386) (Alsabhan, _Sensors_ 2023)

However, as far as we could tell, real-world, existing solutions and pre-trained, readily available models to perform Speech Emotion Recognition in real time are rare. Furthermore, implementing streaming is much more complex than analyzing a single file. Therefore, we decided on using an existing Speech Emotion Recognition model (in our case from [audEERING](https://huggingface.co/audeering/wav2vec2-large-robust-12-ft-emotion-msp-dim)). Then, we can perform a speech emotion analysis of chunks recorded in fixed periods (e.g. 30 seconds). This period length is called _refresh time_ within our application. The resulting latency from a user speaking to a recommendation thus looks like this:

$\text{latency}=\text{refreshTime}+\text{transferTime}+\text{processingTime}$

After the recommendation has then been received and the song has been loaded, the playback can begin. We assumed that the changes in speech emotion would not be drastic and fast-paced over a short period of time, thus making this latency acceptable.

## Current implementation (high-level)


![sequenzdiagramm empfehlungsprozess neu](https://github.com/user-attachments/assets/65da9a5e-b5b3-451f-95da-83d9e4741800)
