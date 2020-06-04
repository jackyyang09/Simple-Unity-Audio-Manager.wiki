Now that you have AudioManager installed, you'll want to get started by adding the **AudioManager** itself to your scene.

# Instantiating AudioManager
To start, navigate to the `GameObject` tab or right-click the space in the `Hiearchy` window, hover over `JSAM`, and click on `AudioManager`.
![](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Get%20Started/gettingstarted01.gif)

This creates a new AudioManager in your scene. The AudioManager is the pillar of JSAM and makes the whole system function.

# Adding your First Sound
To add your sound to AudioManager's library, you'll first want to choose where you want AudioManager to store it's own auto-generated files. You can create your own folder and have AudioManager point to it by going to the `Audio Assets Folder` parameter and clicking the `Browse` button. Alternatively, you can just leave it as it is and AudioManager will generate the missing folder for you.

![](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Get%20Started/gettingstarted02.gif)

Now click the `Add New Sound` button and create your first `Audio File Object`. You can save it wherever you want so long as it's located under the folder you just created.

![](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Get%20Started/gettingstarted03.gif)

After that, go ahead and add your actual `AudioClip` to the `Audio File Object`. If you want to, you can also give your `Audio File Object` a custom category to help with organization. But more on that later.

![](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Get%20Started/gettingstarted04.gif)

The many different customization options included in the `Audio File Object` may seem daunting at first, but you can always mouse over each item to see what they do.

![](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Get%20Started/gettingstarted05.gif)

You can go ahead and add a few more sounds in if you like. But to have AudioManager recognize these sounds, we'll need to generate AudioManager's internal Audio Library.

# Back to AudioManager
`Audio File Objects` aren't immediately recognized by AudioManager, and so every time you add new `Audio Files Objects`, you'll have to re-generate AudioManager's internal Audio Library. Go back to the AudioManager in the scene, and you'll find a nice long button labelled `Re-generate Audio Library`. Clicking on it will not only make AudioManager add all the `Audio File Objects` you made to it's Audio Library, but AudioManager will also generate a C# script that houses a list of enums. The process should only take a few seconds and before long, the pesky warning label tacked to AudioManager will disappear. You can even see a visual representation of AudioManager's Audio Library by expanding the drop-downs at the bottom!

![](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/blob/Media/Media/Get%20Started/gettingstarted06.gif)

To continue learning about JSAM, read up on [Playing Your Sounds](https://github.com/jackyyang09/Simple-Unity-Audio-Manager/wiki/Playing-Your-Sounds)