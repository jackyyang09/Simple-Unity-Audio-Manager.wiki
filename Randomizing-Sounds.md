This guide assumes that you have set up AudioManager and have generated it's Audio Library already. If you'd like to bring yourself up to speed, you can read up on [Getting Started with JSAM](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/wiki/2.-Getting-Started-with-JSAM) and [Playing Your Sounds](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/wiki/3.-Playing-Your-Sounds)

# Sound Randomization
It is important to add variance to your sound playback to ensure that they don't feel same-y or stale to the listener, whether it be by giving a character different voice lines or by having multiple different foot step sounds.

Rather than having to create numerous Audio File Objects for each varying sound, JSAM allows you to customize options in a single Audio File Object to help keep things sounding fresh!

# Library Overview
`Audio File Objects` have an option called `Use Library`. When ticked on, it allows you to add multiple `AudioClips` to your `Audio File Object`. When this `Audio File Object` gets played, it will play a random `AudioClip` in its list of _Files_. 

![Use Library demo](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Randomizing%20Sounds/randomizingsounds01.gif)

Enabling the library option also reveals the `Never Repeat` option, which makes your audio playback even more random by never repeating the same AudioClip twice in a row.

# Pitch Randomization
Randomizing the pitch of your sounds by a small amount is a great way to make things sound less same-y to the player, especially if they're generic sounds that get played in the context of the game world (and not important sounds like UI notifications).

![This isn't a gif](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Randomizing%20Sounds/randomizingsounds02.png)

When you play an `Audio File Object` through JSAM, the sound playback system will apply a modifier to the `AudioClip`'s pitch equal to the amount specified in _Pitch Shift_ either positively or negatively. The default pitch is 1 and the default _Pitch Shift_ is 0.05, so the final pitch will be between 0.95 and 1.05.

You generally want don't want to make the pitch shift value too high, so the maximum pitch shift is kept at 0.5, but a _Pitch Shift_ value of 0.05 is more than enough to shake things up.

# Bonus Tip
The Audio Playback Preview allows you to demo your randomization settings in the inspector, all without entering play mode!

![Playback Preview Demo](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Randomizing%20Sounds/randomizingsounds03.gif)

The _Play_ button plays the first `AudioClip` in your `Files` and applies all pitch shift modifiers while the _Play Random_ button will play a random `AudioClip` in your `Files` with the pitch shift modifiers applied!