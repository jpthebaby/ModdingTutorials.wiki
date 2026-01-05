# 🎨 Texture Modding Tutorial – Demon Slayer: Hinokami Chronicles 2
## 🛠 Tools Required  
- [**FModel**](https://fmodel.app) – For extracting meshes.   
- [**Demon Slayer 2 Mapping File**](https://mega.nz/file/2oYyTTDZ#_6FurHAycBcHQgQ2v0C8_gKmZsde_kuYraUmWJLLMf4) – To View / Export game files.
- [**Sample Project**](https://mega.nz/file/2txgVACB#E4SShDgjhUuIyoFyC_vPJAVPq3Px6D7yRspgtJ4Sf4Y) – Which is made in this Tutorial for Reference
- [**Unreal Engine 5.3.2**](https://www.unrealengine.com/en-US/download) – For Repacking mods.  
      <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%201.png" alt="alt" width="600">


---

## 📂 Steps to change Textures

### 1. **Open FModel**  
   - Locate the game pak files and add it to FModel directory also select `UE5_3` in Unreal Engine Version:  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%202.png" alt="alt" width="800">

### 2. **Add Mapping File**  
   - Go to settings then Enable Local Mapping file.
   - Choose `DemonSlayer2.usmap` file and then Click OK.  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%203.png" alt="alt" width="800">

### 3. **Export Textures**  
_For this tutorial I am exporting `P0011 - Shinobu Academy Outfit` Textures_  

   - Right click the respective Textures and click `Save Texture`  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%204.png" alt="alt" width="800">
 
### 4. **Edit the Textures**  
   - Modify the Exported Textures by using any image editing applications.
   - For this guide the `Yellow Color` changed to `Blue Color`  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%205.png" alt="alt" width="400">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%206.png" alt="alt" width="400">


### 5. **Import Modified Textures into UE 5.3.2**  
   - Open `Unreal Engine 5.3.2` and create `Empty Project`
   - Then import images into UE with the `same folder strucuture` as like in FModel.  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%207.png" alt="alt" width="800">

### 6. **Unreal Engine Settings**
   - Go to `Edit` → `Editor Preferences`, and in the search bar type `Chunk`.
   - `Allow Chunk ID Assignments`  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%208.png" alt="alt" width="800"><br>
   - Go to `Edit` → `Project Settings` → `Packaging` and enable `Use IO Store` option.  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%209.png" alt="alt" width="800">

### 7. **Assing Chunk ID**
   - Rightclick the modified Texture → `Asset Actions` → `Assign to Chunk`
   - Enter the `Chunk ID`. The value can be from `1` to `300`.  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%2010.png" alt="alt" width="800">

### 8. **Pack the Modified Textures**
   - Go to `Platforms` → `Windows` → `Package Project`.
   - Make sure to select `Shipping` option either in `Project settings` or in `Binary Configuration`.  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%2011.png" alt="alt" width="800">

### 9. **Rename the Pak files**
   - Once Packaging done rename the files. Names can be user defined but make sure to add `_P` at the end. _(If not mod will not work)_.  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%2012.png" alt="alt" width="500">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%2013.png" alt="alt" width="500">

### 10. **Move the Mod files**
   - Once Renamed make a new directory called `~mods` on the location where pak files are located.  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%2014.png" alt="alt" width="800">

   - Move the `Renamed files` to this `~mods` directory.  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%2015.png" alt="alt" width="800">
   - Launch the Game
   - The new modified textures were loaded to game.  
 <br><img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/Demon%20Slayer%202%20Texture%20Modding%2016.png" alt="alt" width="800">
---

## 🎥 Video Tutorial  
  - If the tutorial is not clear then watch the below Video Guide.

[Link To Texture Modding Tutorial](https://youtu.be/RUvQTbNvhjQ?si=b_lQMJJ9Y4NB34zQ) 

[![Demon Slayer 2 Texture Modding Tutorial](https://img.youtube.com/vi/RUvQTbNvhjQ/0.jpg)](https://youtu.be/RUvQTbNvhjQ)  

---
