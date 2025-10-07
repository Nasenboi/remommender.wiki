## Challenges
The concept of this application (an application for recommending music based on emotion observed in real-time speech) poses two significant challenges:
1. The retrieval of the emotion within real-time speech
2. The translation of the retrieved data into a song recommendation

Thus, there are two main components of the application: one component to derive emotions from speech, and one component to transform the data into a song recommendation.

### Design considerations
Several methods can be applied to derive information from speech which can be used to influence a song recommendation. We discussed using features such as speaking rate and loudness, but we ultimately decided on a ML-based Speech Emotion Recognition (SER) approach using existing machine learning models. These models provide us with a standardized "measurement" of emotion based on the [PAD emotional state model](https://en.wikipedia.org/wiki/PAD_emotional_state_model) (arousal, dominance, valence), eliminating the need to interpret basic features for deriving emotion information ourselves. This reduced the development complexity significantly and therefore allowed us to save time, which is crucial when tackling a complex project like this. 

For song recommendations, we decided on using an existing recommendation model / algorithm developed previously at the [University of Applied Sciences, Düsseldorf](http://hs-duesseldorf.de/). The recommender calculates an arousal and a valence value for each song, allowing us to map the SER values directly to these features. This approach again reduced the complexity significantly.

#### The real-time issue
Because music has to be recommended quickly enough to match the speaker's current emotion while they are talking, we needed a near real time solution for deriving emotion from speech. There are several papers looking into this subject, for example:

* [Real-Time Speech Emotion and Sentiment Recognition for Interactive Dialogue Systems](https://aclanthology.org/D16-1110/) (Bertero et al., _EMNLP_ 2016)
* [Human-Computer Interaction with a Real-Time Speech Emotion Recognition with Ensembling Techniques 1D Convolution Neural Network and Attention](https://doi.org/10.3390/s23031386) (Alsabhan, _Sensors_ 2023)

However, as far as we could tell, real-world, existing solutions and pre-trained, readily available models to perform Speech Emotion Recognition in real time are rare. Furthermore, implementing streaming is much more complex than analyzing a single file. Therefore, we decided on using an existing Speech Emotion Recognition model (in our case from [audEERING](https://huggingface.co/audeering/wav2vec2-large-robust-12-ft-emotion-msp-dim)). Then, we can perform a speech emotion analysis of chunks recorded in fixed periods (e.g. 30 seconds). This period length is called _refresh time_ within our application. Thus, the resulting latency from a user speaking to a recommendation looks like this:

$\text{latency}=\text{refreshTime}+\text{transferTime}+\text{processingTime}$

Transfer time describes the transfer latency from frontend to backend and processing time describes the time it takes the backend to perform the SER analysis and generate a recommendation.

After the recommendation has been received by the frontend and the song has been fetched, the playback can begin. We assumed that drastic changes in speech emotion would not occur in rapid succession or short periods of time, thus making this latency acceptable.

## Current implementation (high-level)

We decided on implementing the application as a web app with a REST backend. There are two major reasons for this:

1. Browsers already provide various APIs out-of-the-box, for example to interact with a user's microphone (see [MediaStream Recording API](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream_Recording_API)) or to play audio files.
2. There are numerous libraries and frameworks to support both backend and frontend development.

For a more in-depth summary of the technologies we used, see [[Architecture]].

### The recommendation process
The following UML sequence diagram outlines the recommendation process:

![sequenzdiagramm empfehlungsprozess neu](https://github.com/user-attachments/assets/65da9a5e-b5b3-451f-95da-83d9e4741800)

First, the frontend records an audio chunk using the microphone. The length of this chunk is the _refresh time_ explained above. Then, the frontend sends the recorded speech file to the REST backend which performs three actions:

1. It performs the SER analysis
2. It generates a song recommendation based on the features extracted from the speech file
3. It calculates a _switch probability_, i.e. how large the deviation of the emotion is compared to the previously observed values and how likely the song should therefore change

If the switch probability returned by the backend exceeds a given threshold, the song is changed and a new song is played. This _switch threshold_ can be customized by the user within the frontend.

We have also added a _session_ feature. If this feature is active, songs that have already been played are stored inside a session and are excluded from being recommended again. This ensures that no song is being played twice. If this feature is active, the frontend notifies the backend whenever a new song has started playing, as shown in the sequence diagram.

Please note that the diagram is simplified. Method names / signatures might not match the names within the code. This is purely to improve readability.

To learn more about how the underlying algorithms work, see [[Recommendation algorithm explained]].