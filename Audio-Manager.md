This manager is setup using the singleton design pattern. It can be accessed anywhere in the project with the following syntax:

`AudioManager.Instance.[method]`

Here is a list of currently supported functions:

| Methods                                  | Description |
| ---------------------------------------- | ------------------------------------------------------------------------ |
| **SetMixerMasterVolume(float value)**    | Set the mixers Master Volume based on the float passed in  |
| **SetMixerMusicVolume(float value)**     | Set the mixers Music Volume based on the float passed in  |
| **SetMixerAmbienceVolume(float value)**  | Set the mixers Ambience Volume based on the float passed in  |
| **SetMixerEffectsVolume(float value)**   | Set the mixers Effects Volume based on the float passed in  |
| **SetMixerUIVolume(float value)**        | Set the mixers UI Volume based on the float passed in  |
| **PlayMusicAudio(AudioClip clip)**       | Play Music with the passed in AudioClip to its designated AudioSource. Looping is enabled by default  |
| **PlayAmbienceAudio(AudioClip clip)**    | Play Ambience sound effects with the passed in AudioClip to its designated AudioSource  |
| **PlayEffectsAudio(AudioClip clip)**     | Play Effects sound effects with the passed in AudioClip to its designated AudioSource  |
| **PlayUIAudio(AudioClip clip)**          | Play UI sound effects with the passed in AudioClip to its designated AudioSource  |
| **PlayDefaultButtonClick**               | Play default Button click sound effect |
| **PlayDefaultBackButtonClick**           | Play default back Button click sound effect  |
| **PlayDefaultButtonHover**               | Play default Button hover sound effect  |

***

_For more information regarding what's accessible on Audio Sources, Audio Clips & Audio Mixers, please checkout the links below:_

* https://docs.unity3d.com/Manual/class-AudioSource.html
* https://docs.unity3d.com/Manual/class-AudioClip.html
* https://docs.unity3d.com/Manual/class-AudioMixer.html