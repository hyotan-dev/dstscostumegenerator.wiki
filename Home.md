This is a simple tool to create custom outfits for *Digimon Story: Time Stranger*.  
Fill in all fields, download the ZIP, and add the generated files to your mod. You only need to include the 3D model files.  

- The item will be automatically added to the Bartender's shop and the clothing shop in Shinjuku. You can edit that in `shop.mbe`.
- The "indoor model" is the one used in Inari's house. The only difference is that it wears slippers. You can use the same model both outdoors and indoors (just write the same model name in both fields).
- Only edit the "face model" fields if you are using custom face models. Otherwise, leave as default.
- If the costume doesn't have a face model (i.e. it's wearing a helmet that covers the entire head), you can leave that field empty.
- The outfit name will be the same for all languages. To change it, edit `item_name.mbe` and `item_ruby.mbe` inside `patch_text[id].mbe`:
  - patch_text00 - Japanese
  - patch_text01 - English
  - patch_text02 - French
  - patch_text03 - Spanish EU
  - patch_text04 - German
  - patch_text05 - Italian
  - patch_text07 - Portuguese LA
  - patch_text09 - Korean
  - patch_text10 - Chinese Traditional
  - patch_text11 - Chinese Simplified
  - patch_text30 - Spanish LA

To learn what each generated file does, check the [Generated Files page](https://github.com/hyotan-dev/dstscostumegenerator/wiki/Generated-files).
