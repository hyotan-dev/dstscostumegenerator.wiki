If you decide to use custom face models, keep in mind that:

- Faces can't reuse existing animations. If you add them to `aim_setup.mbe`, the game will ignore them.  
Instead, every animation file from the base face model (`pch001a` and `pch001a`) must be copied and renamed. This is around 651 animation files for both protagonists (roughly 10 MB). For batch-renaming files, use [Advanced Renamer](https://www.advancedrenamer.com/download). If you skip this step, the custom face will be completely unanimated.  
- Some Blender add-ons break certain parts of the face model, such as the teeth and eyelashes. To fix this, select the armature, enter Edit Mode, and go to `Bone → Custom Properties` in the side panel. Then, uncheck the "dsts-geometry" option for the following bones: `u_teeth`, `d_teeth`, `r_eyeh` and `l_eyeh`.
