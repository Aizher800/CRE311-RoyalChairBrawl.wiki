We are using **Unity version 2019.3.5** for our project.

## File Organisation
The following files should always be in your working copy of the project. They should not be renamed without consulting the tech lead.
* Scripts - all .cs files
* Animations - animation controllers and .fbx files
* Materials - all .mat files
* Resources - may contain subfolders such as Images and Audio
* Scenes - any scenes present in the game

Check [Naming Standards](https://github.com/Aizher800/CRE311-RoyalChairBrawl/wiki/Naming-Standards) for some extra guidance with files.

## Github Guidelines
Please be aware of what files you're committing each time you push to master. **Binary files**, like images for example, can quickly inflate the size of the project. **Text files**, such as code, are less of a worry because they are smaller.
1. Work on **separate scenes**. You can use **prefabs** to carry assets across
1. Don't work on the same binary file as other team members
1. Don't duplicate another member's changes
1. Don't use the revert commit feature

### Conflict Resolution
Sometimes conflicts occur when trying to push your commits or merge branches. According to file type, these should work as solutions.

**Text files:** No big deal, work with the other merger to correct the clashing lines of code.

**Binary files:** One image will have to be replaced by the other, work with the team to decide which should stay.

## Environmental Layout 
### Background 
A 2D plane with a texture of mountains.

In front of that is a forest made from 2D planes, with tree textures (have a handful of tree variations).

### Foreground
In front of that is the 3D platform, three platform variations with one being the width of the arena, these platforms take the shape of rocks.

Placed sporadically on the platforms are small 2D planes with a texture depicting a tuft of grass. 

## Export Formats 
**3D models** are to be exported from MAYA as FBX files. Be sure to "delete by type, history".

With **animations**, just export the rig and check the animation box on export settings.

***
**Contributors:** Brock & Erin

**Reviewed by:** Matt - 08/05/2020
