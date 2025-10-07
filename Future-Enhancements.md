### Include Additional Features
* Enhance recommendations by including more features within the algorithm, such as:
  * Speaking rate
  * Speaking loudness
  * Sentiment analysis of the spoken content, making the algorithm aware of the context of what is actually being said
* Outcome of this change: more precise recommendation

### Microphone Level Detection
* Start recording only when words are actually being spoken instead of recording continuously
* Outcome of this change: less performance overhead, less room for error because no unnecessary information is being processed, less unnecessary song changes

### Smooth Transition Between Songs
* Fade songs in and out when the song changes
* Outcome of this change: smooth song transition

### Filter by Multiple Genres
* Allow the user to choose more than one genre when filtering recommendations
* Outcome of this change: more filtering / customization options

### More Song and Album CRUD Actions
* Add a list of songs, add an option to delete albums, add an option to upload an entire album within the frontend, add a search feature ...
* Outcome of this change: better song / album library management

### Use Open Source Models
* Use different, open-source ML models for SER / song feature extraction
  * The model currently used for SER is free-to-use but not Open Source. Furthermore, its license prevents commercial use.
  * The models used to generate the song features for the recommendations are custom-trained, closed source and subject to intellectual property.
* Outcome of this change: better collaboration, app can be used by significantly more people