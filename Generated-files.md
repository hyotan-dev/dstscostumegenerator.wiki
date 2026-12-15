This is an overview of the files created by the Costume Generator and their purpose:

📁 **patch / data**

- 📁 **anim_setting.mbe**
	- 📄 **001_same_animation_data.ap.csv**: Tells the game to reuse existing animations rather than creating duplicate animation files. All the costumes generated with this tool will use the animations from `pc001a` (Dan) and `pc002a` (Kanan). 
- 📁 **battle_union_model_face.mbe**
	- 📄 **000_battle_union_model_face.csv**: Controls character facial expressions during specific actions, such as when using Cross Arts. Only appears when using a custom face model.  
- 📁 **item.mbe**
	- 📄 **000_item_parameter.ap.csv**: Basic item parameters, like price, name and description ID, category, and so on.  
- 📁 **lod_chara.mbe**
	- 📄 **000_lod.ap.csv**: Controls level of details and outline visibility.  
	- 📄 **001_lod_model.ap.csv**: Defines the name of the LOD model. For outfit models, it should be empty.  
- 📁 **model_costume_change.mbe**
	- 📄 **001_model_costume_change.ap.csv**: Defines the costume ID, and the model used outdoors and indoors (the the internal costume name defined in `union_model.mbe`).
- 📁 **model_setting.mbe**
	- 📄 **000_model_setting.ap.csv**: Controls basic model parameters, like size.  
- 📁 **shop.mbe**
	- 📄 **001_shop_lineup.ap.csv**: Determines which items are available for purchase at each shop. `9` is the clothing shop in Shinjuku. `91`, `92`, `93`, `94`, `95` and `96` correspond to the Bartender shop at different points in the story.
- 📁 **union_model.mbe**
	- 📄 **000_union_model.ap.csv**: Contains the internal costume name and the name of the 3D models of the body and the face. ⚠️ The values in the first column must be exactly 13 characters long, and start with `pc001` or `pc002`. Otherwise, the game crashes when attempting to load the operator model during cutscenes. The Costume Generator handles this automatically.

📁 **patch_text## / text**
- 📁 **item_explanation.mbe**
	- 📄 **000_Sheet1.ap.csv**: Costume description. 
- 📁 **item_name.mbe**
	- 📄 **000_Sheet1.ap.csv**: Costume name. 
- 📁 **item_ruby.mbe**
	- 📄 **000_Sheet1.ap.csv**: Sorting name. It should match the costume name (plain text, without color coding or images).  
