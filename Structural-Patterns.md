## Pattern 6: Adapter Pattern

Adapter pattern involves a single class which is responsible to join functionalities of independent or incompatible interfaces. For example, a USB-C to HDMI hub can be considered as an adapter between a USB-C interface and HDMI interface. 

### Implementation
Let's say we have a MediaPlayer interface and concrete class AudioPlayer implementing the MediaPlayer interface. AudioPlayer can play mp3 format audio files by default. Let's assume we also have another interface AdvancedMediaPlayer and concrete classes implementing the AdvancedMediaPlayer interface. These classes can play vlc and mp4 format files. We want to make AudioPlayer to play other formats as well. To attain this, we have created an adapter class MediaAdapter which implements the MediaPlayer interface and uses AdvancedMediaPlayer objects to play the required format. AudioPlayer uses the adapter class MediaAdapter passing it the desired audio type without knowing the actual class which can play the desired format. 

### My observations