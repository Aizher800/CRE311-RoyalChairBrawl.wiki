## Important thing to do First


### Change unit from Centimeter to Meter

There is one thing which must be known before we decide to export on Maya. Please consider that once it has been exported, you will most likely find that the object is probably very tiny, almost naked to Unity's eye if you haven't changed the settings correctly in Maya.

The screenshot below shows what I mean:
![](https://i.imgur.com/j6DkGob.png)

The yellow highlight is what typically happens when you export the FBX without changing the unit from centimeter to meter on Maya. On the screenshot, the cube on the left is set in metres. If you are having this issue, go to:

1. Windows
2. Settings/Preferences
3. Preferences

![](https://imgur.com/D5EFePT.png)

4. Settings
5. Working Units
6. Linear. Change centimeter to meter

![](https://imgur.com/mfs9KGF.png)

If you've started making something already and forgot this step, you can change it still first. Then make a new cube, which will be 1mx1mx1m after the settings change. It will help you reference how big the model you made should be.

**_Brock, this is important. Imagine Matt beating you up every time you don't do this. You'd be dead, Brock. You'd be dead._**

## Directions to export as FBX on Maya

On Maya, go to:

1. File
2. Export All or Export Selection (Export All is everything on the scene, or Export Selection to export things that are currently selected. Make sure you haven't missed any selections.)
3. Change Files of type to FBX export

Name the file appropriately, as explained in the [Naming Standards](https://github.com/Aizher800/CRE311-RoyalChairBrawl/wiki/Naming-Standards) page.

If there are any animations, export the rig instead of the model. This helps cut down the file size. Then check the animation box, as shown below.

If there are no animations and just exporting the model, uncheck the animation box.

![](https://imgur.com/f1iNWeA.png)

Lastly, make sure also to uncheck Cameras, Lights and Audio as shown above.

Export the file onto the correct repository. If it belongs to the Art repository, then please place it there. If you haven't joined the Art Repository yet, do so [here](https://artssvn.murdoch.edu.au:443/studentgit/RoyalChairBrawlArt.git).


## Pro Tip

### Delete history before exporting.
On Maya, go to:

1. Edit
2. Delete by Type
3. History

![](https://imgur.com/YPZbeSR.png)

Not too important, but it's worth doing as it reduces some lag, due to deleting history information that is probably not required anymore.


### Combine your model into one object.
If your model is composed of multiple objects, it is best to combine them into one before exporting (idk, use your better judgement).
Make sure what your exporting is just the one object.

***
**Contributors:** Aisha & Brock

**Reviewed by:** Brock - 08/05/2020
