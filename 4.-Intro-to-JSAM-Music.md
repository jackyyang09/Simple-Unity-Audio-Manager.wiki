If you haven't already added AudioManager to your scene, you are recommended to read up on [Getting Started with JSAM](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/wiki/Getting-Started-with-JSAM).

# Differences between Music and Sound
JSAM treats music and sound differently and thus, allows you to add music using `Audio File Music Objects`.

Here are some ways Music differs from Sounds
* Music is played at the highest priority level (sounds drown each other out while music always plays)
* Each `Audio File Music Object` can only hold a single AudioClip (where `Audio File Objects` can hold multiple)
* `Audio File Music Objects` do not randomize their pitch on play.

Besides that, Music and Sounds each get their own dedicated volume channels and can be changed (or muted) at any time.

# Adding Music
The process of adding music to JSAM is mostly the same as adding sound.
* Click on AudioManager in the hierarchy to reveal the inspector
* Click the `Add New Music File` button
* Give your music file a name and fiddle with the file's settings as needed
* Go back to AudioManager and click on `Re-generate Audio Library`

If everything worked out, clicking on AudioManager's Music Library should show your new music!

# Playing your Music
Music is played mostly the same way as sound is. If you want to quickly play your new music in the scene, you can just add a new `Audio Player Music` object. You can add one by right-clicking in the hierarchy, hovering over `Audio`, then hovering over `JSAM` and selecting `Audio Player Music`.

![](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Intro%20to%20Music/introtomusic01.gif)

The alternative is to just add `Audio Player Music` as a component to an existing GameObject.

Just like the normal `Audio Player`, `Audio Player Music` has a series of options that lets it play its designated music when the scene starts or when the component is enabled.

# Playing your Music from Script
Playing your music from script can be accomplished with just one line of code

![](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Intro%20to%20Music/introtomusic02.gif)

As always, remember to include the namespace `JSAM` if you plan on using AudioManager in your script often!

To continue learning more about music in JSAM, continue reading in 