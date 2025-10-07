This user guide will help you understand the basic workflow of the remommender application.  

# Recommendation Process
To start an emotion based music recommendation session, visit the homepage of your hosted remommender server.  
> Note: No public hosting is available yet, as the Software is not in a secure and releaseable state yet.
> To use the remommender app, you have to host a server yourself, see [[Installation]]

<img alt="Homepage" src="https://github.com/user-attachments/assets/386ce130-d793-4d71-9bab-35e6192b348c" />


From there you can start recording your voice by clicking the microphone button. Allow the recording of your specified microphone, if the browser asks. Now the recommended music is ready to play!
If no music is getting recommended yet, it could be because no songs are present in the database, see next chapter. 

You can display statistics as well:

<img alt="remommender" src="https://github.com/user-attachments/assets/91e38091-e577-4677-b677-e8357b6f87d1" />


# Add new Songs and Albums

You can add your own favorite albums to the database!  
To do this, click on the plus icon of the left sidebar on the homepage. This will navigate you to a new page to add your songs, which will look like this:

<img alt="New_Song_Page" src="https://github.com/user-attachments/assets/61c91941-1f8c-4dcb-8a6f-e88cd07435f2" />

Fill the form and upload a song to add it to the database. You can choose to either create a new album with it, or use an existing one. Of course you can add an album artwork as well.  

To verify that your music has been added to the database click on the library icon on the left sidebar. This will lead you to the albums page, which shows all available albums:

<img alt="Album_Page" src="https://github.com/user-attachments/assets/ebd22ab8-d678-4168-b96f-c3d352af08b2" />

> Note: If you just want to hear some music, you can play the songs from there!  
> Click on any album and you will see the songs it contains. You can either play one, or all of them.

# Settings

Now that you understand the basic workflow and how to add new songs to the database, you may want to further customize your music recommendation session. This can be done via the settings button on the homepage. There are multiple settings you can edit.

## Base Settings

<img alt="Base_Settings" src="https://github.com/user-attachments/assets/27853320-c2ac-4aeb-9454-ee2126258549" />

|Setting|Description|
|-|-|
|Refresh Time|Sets the time interval in which your speech gets sent to the backend server. The lower the number the more reactive the music recommendation will be, whereas a higher value will lead to more stable experience. |
|Switch Threshold|The threshold when the next song should be played, based on the slope of the current emotion, compared to the past emotion samples.|
|Arousal / Valence Weight|This weight lets you decide if the song transitioning should be more biased to one of the two given emotion dimensions.|
|Invert Arousal|This will invert the arousal value, which will lead to a song recommendation opposite of the estimated emotional arousal of your speech.|
|Invert Valence|This will invert the valence value, which will lead to a song recommendation opposite of the estimated emotional valence of your speech.|

## Session Settings

To keep track of the estimated emotional state of your speech, session cookies are used. Previously played songs are saved in the session as well.  
> Note: If you end your current session and do not start a new one, previously played songs are not noted as well as the past emotion samples.  
> First and foremost this will lead to a very high switch probability, meaning the song will change with every interval.  
> Secondly songs may be  recommended twice.

<img alt="Session_Settings" src="https://github.com/user-attachments/assets/b6c6012b-678a-486a-9732-5c88856c616a" />

|Setting|Description|
|-|-|
|Session|With the session switch you can start a new session and end the current one.|
|Clear Session|This button will clear your current session data.|

## Filter Settings

The music recommendation may not only based on the estimated emotion of your voice.  
All of the features below are estimated using different machine learning models.  
You are free to add additional filters to the recommendation:

<img alt="Filter_Settings" src="https://github.com/user-attachments/assets/714e382a-6b84-4126-8082-d696a18b0781" />

|Setting|Description|
|-|-|
|Genre|The genre of the song (each song has 3 most likely genres, the chosen genre will be in the top 3)|
|Authenticity|An abstract value describing the uniqueness of a song. A high authenticity is more acoustic most of the time.|
|Timeliness|An abstract value describing the likeliness that the song was composed for a modern era.|
|Complexity|An abstract value describing the musical complexity of the song overall.|
|Danceability|An abstract value describing the likeliness to be a danceable track.|
|Tonal|An abstract value describing the amount of tonality of the whole song.|
|Voice|An abstract value describing the amount of voice over the whole song.|
|BPM|The tempo of the song in beats per minute (BPM).|