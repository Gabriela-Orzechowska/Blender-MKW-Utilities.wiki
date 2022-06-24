# Plugin Tutorial

# **Notes**
___AREA Section to be made___   
This plugin requires [KMP Cloud](https://wiki.tockdom.com/wiki/KMP_Cloud) to export [KMP](https://wiki.tockdom.com/wiki/KMP) data.

# **Installation**
Download the newest verion of the plugin from [GitHub](https://github.com/Gabriela-Orzechowska/Blender-MKW-Utilities/releases/latest).  
In Blender, go to `Edit → Preferences → Addons → Install`, and select the downloaded ZIP file.  
**Installing `__init__.py` file only will break this plugin as well as possibly some others!**

# **KCL Editing**
## Window
![](https://cdn.discordapp.com/attachments/946072225419776030/987413024333774919/unknown.png)
## Settings
Under KCL Settings you can change how flags are applied.  

**Material settings:**
- _Random color_
- _Keep original_: Material won't be changed  

**Name settings:**
- _Flag only_: changes the name of the mesh to flag only format (eg. _16_F00D6)
- _Add type label_: adds KCL flag type into the name of the mesh (eg. STICKY_ROAD_16_F00D6)
- _Add type and variant label_: adds KCL flag type and variant into the name of the mesh (eg. STICKY_ROAD_006_16_F00D6)
- _Add to original_: adds flag name into current mesh name (eg. Bridge -> Bridge_00_F0080; Bridge_00_F0080 -> Bridge_16_F0016)

## Applying Flags
Under KCL Utilities you can change which flag to apply.  

_Type_: The plugin supports all possible KCL flag collision types. (Road, Wall, Boost Panel etc.)  
_Variant_: Defines variant of specific flag type. (eg. For Offroad: Grass, Dirt, Mud etc.)  

The plugin supports also all possible collision flags:
**For Road types**:  
- _Shadow_: Defines which [BLIGHT](https://wiki.tockdom.com/wiki/BLIGHT_(File_Format)) effect to apply to objects. (Usually 0, 1 is used for shadows)  
- _Trickable_: Allows player to make stunt tricks
- _Drivable_: Non-drivable road (also known as _reject road_) pushes players away.

**For Wall types**:
- _Bounce_: Disabling this flag won't cause players to bounce when colliding. Also used to avoid _Bean Corners_.

**For Fall boundaries**:
- _KMP Index_: If fall boundary uses object like [_pocha_](https://szs.wiimm.de/cgi/mkw/track-ref/object/pocha), this will define which entry of object in KMP to use. (Index defines in Setting 1 of the object)
**For Force Recalculation**:
- _AREA Index_: Defines to which AREA reroute enemies and items.

## Exporting KCL
[Wiimms SZS Tools](https://szs.wiimm.de/wszst/) are required to export KCL.  
When exporting KCL various settings can be modified:
- _Selection only_: will export only currently selected meshes.
- _Scale_: will export KCL at specific scale. (if you export you FBX at scale of 1.0, export KCL at scale 100).
- _Lower Walls_: This option will lower all walls in order to avoid _Bean Corners_.
  - _Lower Walls by_: Defines by how far walls should be lowered (Default: 30).
  - _Degree_: Fines the maximum angle of the wall inclination that can be lowered (Default: 45).
- _Weak Walls_: Automatically applies a special flag to the walls near road to avoid _Bean Corners_.
- _Drop Unusued_.
- _Drop Fixed_.
- _Drop Invalid_.
- _Remove facedown road_.
- _Remove faceup walls_.


