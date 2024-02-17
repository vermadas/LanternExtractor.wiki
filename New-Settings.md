The following are new options in the `settings.txt` that apply when exporting to glTF format.

`ServerDatabasePath` - Optional - only required for certain features. See [Setting Up a Database Connection](Setting-Up-a-Database-Connection) for more information

`ExportZoneRegions` - This option will export meshes associated with the BSP Tree Nodes that have region metadata associated with them. Some types of region data include zone lines, water, and slippery. Metadata will be written to the `extras` property on associated meshes in the glTF JSON.

`ExportZoneWithDoors` (Requires DB connection). Door objects will be placed in zones when exported. Locations are queried from the database. Some doors that automatically rotate, such as windmill blades and certain lights in Ak'anon, will include animation.

`ExportZoneCharacterVariations` (Requires DB connection). By default, all characters in a zone's associated client files will be exported in the `Characters` folder with their base material settings. If you turn on this option, the database will be queried and the following will also be exported:
* Player character models for any NPCs that spawn in the zone, with their appropriate equipment
* Any NPCs that spawn in the zone that have a model that resides in `global_chr`. Skeletons, elementals, etc. Plus any variations.
* Any NPCs that spawn in the zone that do have a model in the zone's associated `_chr` file that have any sort of variation.

"Variation" can mean any combination of an alternate head mesh, alternate face, alternate skin/material, or held equipment.

Player character models will be exported with the NPC name and ID in the filename. All others will be exported with the following pattern:

[RaceGender code]_[2 digit skin index]-[2 digit face index]-[2 digit head mesh index]-[3 digit item ID for held Primary]-[3 digit item ID for held Secondary]

`LightIntensityMultiplier` - This allows you to export a zone with light instances included, utilizing glTF's `KHR_lights_punctual` extension. This value is a decimal. If you leave it at `0.0`, no lights will export. Otherwise, this value is used as a multiplier with what the LanternExtractor calls LightInstance.Radius, from the EQ client files. The number of lights in a zone can range into the hundreds, and renderers will have issues if there are too many. Some fail to load correctly (three.js) or only render a subset of the lights (babylon.js). They do all import into Blender, but Blender will also fail to render any if there are too many in the scene. In order for this feature to be useful, you'll have to hide, disable rendering, or delete any lights outside of specific areas of interest. 

Because the handling of light rendering seems to vary depending on the renderer, I've left this intensity multiplier configurable vs. a boolean on or off. If importing into Blender, I've found the value 54.35 roughly translates EQ's radius values to Blender's Power (watts). 1.0 seems to work well for others.

`ExportZoneObjectsWithSkeletalAnimations` - Some objects have skeletal animations. Normally they export static, but if you turn this on, they will have animations included. This has a HUGE caveat, however. Due to the way glTF is structured, a given armature and attached animations can only be associated with one mesh. Outdoor zones in Kunark and Velious have hundreds of trees with skeletal animations. If you export one of those zones with this option turned on, the exporter will take an extremely long time to process. The resulting output will be enormous to the point where they'll likely be unusable. There are some indoor zones that have a few objects with skeletal animations, but otherwise, it's best just to leave this at `false`.

`ExportZoneScale` - The scalar applied to zones exported to glTF to convert EQ units to glTF units, which are typically interpreted as meters. The default 0.2 gives what I consider a close approximation of real world scale.

`SeparateTwoFacedTriangles` - Some EQ meshes have a pattern where three vertices are shared by two triangles with different winding orders. The glTF format itself is fine with this and it usually displays as expected with most renderers. However, Blender has a limitation where three vertices can only have one face. If you try to import a glTF mesh into Blender that has two faced triangles, one face will be discarded, and your mesh will have holes. With this option turned on, a second set of vertices that have duplicate positions but inverse normals will be created for any triangles found sharing vertices with another, so that both faces are preserved. If you plan on importing into Blender, it's recommended to set this to `true`.

`ExportedAnimationTypes` - Animations are prefixed with a single letter to designate what type they are:
* p = Passive 
* o = Idle
* l = Locomotion 
* c = Combat
* d = Damage
* t = Spell/Instrument
* s = Social (emotes)

Character model exports will only include the animations prefixed in this comma delimited string. For example, if set to `o,c` only Idle and Combat animation types will be exported.