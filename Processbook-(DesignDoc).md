# SoundRec

### ORIGINAL CONCEPT
A smart-device can be used to record audio. In case of an interview or a lecture audio recordings can be very long.  Listening back to the audio and finding a specific part can be a hassle.  Pinning (adding annotations) the audio while recording can make this easier. 
The user can pin certain points in time when recording or add notes. The user can also add notes afterwards by accessing the pins or adding new pins. Pins can have different colors and can be used for different organization purposes for example.

### CONCEPT FOR MINIMAL VIABLE PRODUCT
An app in which audio can be recorded and stored.

### FEATURES
The minimal viable product will have the following features:
* Recording audio
* Storing audio files on the device
* Browsing through audio files
* Renaming files
* Deleting files
* Playback of an audio file of choice
* Control of the playback, such as pause, play, fast forward and fast backward

Features that will make "SoundRec" into "SoundPinner" (original concept):
* Adding pins to audio files
* Adding notes to audio files
* Organizing audio files

Other features that are interesting:
* Sharing audio with pins and notes, through email, facebook, etc.
* Export into WAV and/or mp3
* Creating a document of the notes
* Visualized audio recording
* Visualized audio with pins and messages

### Data & APIs
The audio data needs to be recorded and stored. Also the notes and pins need to be stored and linked to the audio file.  Audio will be recorded using the built in microphone in the smart-device.
APIs that will be used for recording:
* MediaRecorder
* MediaPlayer

### USER INTERFACE DESIGN
![Interface sketches](https://raw.githubusercontent.com/yasminakada/soundpinner/master/doc/sketches.jpg)

![First mock-ups  for the recording feature.](https://raw.githubusercontent.com/yasminakada/soundpinner/master/doc/recording-audio-mockups.jpg)
For larger image: [RECORDING INTERFACE](https://raw.githubusercontent.com/yasminakada/soundpinner/master/doc/recording-audio-mockups.jpg)

![First mock-ups for the browsing feature.](https://raw.githubusercontent.com/yasminakada/soundpinner/master/doc/browsing-audio-mockups.jpg)
For larger image: [BROWSING INTERFACE](https://raw.githubusercontent.com/yasminakada/soundpinner/master/doc/browsing-audio-mockups.jpg)

The final interface differed from the images shown above:

![Final Interface Design](https://raw.githubusercontent.com/yasminakada/soundpinner/master/doc/mockup-final-mvp-2.png)
For larger image: [FINAL INTERFACE](https://raw.githubusercontent.com/yasminakada/soundpinner/master/doc/mockup-final-mvp-2.png)

The final appdesign was made with keeping in mind the transition from "SoundRec", a simple audio recording application, to "SoundPinner", an audio recording organizer. Each screen should be as minimalistic as possible and leave room for the extra functionality which might be implemented. Unfortunately there was no time for the implementation of adding pins and notes to audio.

### DESIGN CHOICES
##### Recording
For clean design recording is kept very minimal and clean. After recording has been stopped, the user is asked to change the computer generated name into something more fitting. The user can also keep the name it was given by the app. All recordings are stored on the device and can be accessed in app and also from a computer when connected to one.

#### Browsing
Every recording is shown in a list. The application will look for all files on the device in the SoundPinner folder. I have considered using a database to store information about the files recorded. I have chosen not to do this, because files can be removed from the device without the app being aware of it (from the computer). This will lead to a discrepancy between the database and the actually existing files. Therefore the app will check the folder for all readable files and list those.

#### LISTENING
When a file has been chosen for playback, a new activity pops up. This activity is in landscape mode. Landscape mode offers more room for the seekbar. Also, since the initial plan was to make "SoundPinner", the space requirements for SoundPinner were kept in mind.

#### RENAMING and DELETING
When a file is about to be renamed or deleted the user is always asked to confirm this. This is done using a dialog.

### POTENTIAL PROBLEMS
Visualization of the audio together with the pins and notes could be a very difficult task. Also, the app should allow quick pinning, which means that the device should not lock the screen while recording. This will delay the the user because the user might need to unlock the screen before he can access the app. Audio recovery might also be needed when the app closes unexpectedly so no recordings are lost. 

### ON THE MARKET NOW
There are many audio recording applications, which allow the user to record and store audio. To my knowledge there are no applications designed for organizing audio with pins and notes or similar.