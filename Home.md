# Soundpinner: App for mapping audio.

![Soundpinner, efficient mapping of audio](https://raw.githubusercontent.com/yasminakada/soundpinner/master/sounpinner-logo-example.jpg) 

### IDEA
A smart-device can be used to record audio. In case of an interview or a lecture audio recordings can be very long.  Listening back to the audio and finding a specific part can be a hassle.  Pinning the audio while recording can make this easier. 
The user can pin certain points in time when recording or add notes. The user can also add notes afterwards by accessing the pins or adding new pins. Pins can have different colors and can be used for different organization purposes for example.

### FEATURES
Minimal features will be:
* Recording audio files
* Adding pins to audio files
* Adding notes to audio files
* Organizing audio files
* Browsing through audio files

Other features that are interesting:
* Sharing audio with pins and notes
* Creating a document of the notes

### Data & APIs
The audio data needs to be recorded and stored. Also the notes and pins need to be stored and linked to the audio file.  Audio will be recorded using the built in microphone in the smart-device.
APIs that will be used:
* AudioRecord
* AudioTimeStamp
* AudioTrack
* AudioManager

### INTERFACE SKETCHES
![Interface sketches](https://raw.githubusercontent.com/yasminakada/soundpinner/master/sketches.jpg)

### POTENTIAL PROBLEMS
Visualization of the audio together with the pins and notes could be a very difficult task. Also, the app should allow quick pinning, which means that the device should not lock the screen while recording. This will delay the the user because the user might need to unlock the screen before he can access the app. Audio recovery might also be needed when the app closes unexpectedly so no recordings are lost. 

### ON THE MARKET NOW
There are many audio recording applications, which allow the user to record and store audio. To my knowledge there are no applications designed for organizing audio with pins and notes or similar.
