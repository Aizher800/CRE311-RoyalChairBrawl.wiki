## Things to consider

There is one thing which must be known before we decide to export. Please consider that once it has been exported, you will most likely find that the object is probably very tiny, almost naked to Unity's eye if you haven't changed the settings properly in Maya.

This is what I mean:
![](https://i.imgur.com/j6DkGob.png)

The yellow highlight is what normally happens when you export the FBX without changing the unit from centimeter to meter on Maya. On the screenshot, the cube on the left is set in metres. If you are having this issue, go to:

1. Windows
2. Settings/Preferences
3. Preferences

![](https://imgur.com/D5EFePT.png)

4. Settings
5. Working Units
6. Linear. Change centimeter to meter

![](https://imgur.com/mfs9KGF.png)

If you've started making something already and forgot this step, you can change it still first. Then make a new cube, which will be 1mx1mx1m after the settings change, will help you reference how big the model you made should be.


## Export Formats 
3D models are to be exported as FBX files.

be sure to "delete by type, history"

Check the animation box on export settings when exporting animations. when exporting animations export just the rig.  