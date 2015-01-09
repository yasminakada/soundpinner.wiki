# Soundpinner: App for mapping audio.

![Soundpinner, efficient mapping of audio](https://raw.githubusercontent.com/yasminakada/soundpinner/master/images/sounpinner-logo-example.jpg) 


### IDEA
A smart-device can be used to record audio. In case of an interview or a lecture audio recordings can be very long.  Listening back to the audio and finding a specific part can be a hassle.  Pinning the audio while recording can make this easier. 
The user can pin certain points in time when recording or add notes. The user can also add notes afterwards by accessing the pins or adding new pins. Pins can have different colors and can be used for different organization purposes for example.

### FEATURES
The minimal viable product will have the following features:
* Recording audio files
* Storing audio files on the device
* Browsing through audio files
* Renaming audio files
* Playback audiofile
* Control of the playback, such as pause, play, fast forward and fast backward

Featurs that will make the soundpinner what it is intended to do:
* Adding pins to audio files
* Adding notes to audio files
* Organizing audio files

Other features that are interesting:
* Sharing audio with pins and notes, through email
* Export into WAV and/or mp3
* Creating a document of the notes
* Visualized audio recording
* Visualized audio with pins and messages
### Data & APIs
The audio data needs to be recorded and stored. Also the notes and pins need to be stored and linked to the audio file.  Audio will be recorded using the built in microphone in the smart-device.
APIs that will be used:
* AudioRecord
* AudioTimeStamp
* AudioTrack
* AudioManager

### USER INTERFACE DESIGN
![Interface sketches](https://raw.githubusercontent.com/yasminakada/soundpinner/master/images/sketches.jpg)

![First mock-ups  for the recording feature.](https://raw.githubusercontent.com/yasminakada/soundpinner/master/images/recording-audio-mockups.jpg)
For larger image: [RECORDING INTERFACE](https://raw.githubusercontent.com/yasminakada/soundpinner/master/images/recording-audio-mockups.jpg)

![First mock-ups for the browsing feature.](https://raw.githubusercontent.com/yasminakada/soundpinner/master/images/browsing-audio-mockups.jpg)
For larger image: [BROWSING INTERFACE](https://raw.githubusercontent.com/yasminakada/soundpinner/master/images/browsing-audio-mockups.jpg)

The final interface will most likely differ from the images shown above. The sketches and designs will be used as a guideline.

### POTENTIAL PROBLEMS
Visualization of the audio together with the pins and notes could be a very difficult task. Also, the app should allow quick pinning, which means that the device should not lock the screen while recording. This will delay the the user because the user might need to unlock the screen before he can access the app. Audio recovery might also be needed when the app closes unexpectedly so no recordings are lost. 

### ON THE MARKET NOW
There are many audio recording applications, which allow the user to record and store audio. To my knowledge there are no applications designed for organizing audio with pins and notes or similar.