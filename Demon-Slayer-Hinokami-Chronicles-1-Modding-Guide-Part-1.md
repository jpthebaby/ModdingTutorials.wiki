# 🎨 Textuure Modding Tutorial – Demon Slayer: Hinokami Chronicles

This is the full transcript for the **Texture Modding Tutorial** in Demon Slayer: Hinokami Chronicles. Follow step-by-step to change character outfit textures.

---

## 📂 Steps  

**Step 1 – Required Tools**  
You will need the following tools:  
- UModel – extract textures from the game  
- Unreal Engine 4.25+ – edit and rebuild textures  
- UnrealPak – repack modified files into `.pak` mods  
- Asset Editor – optional, not used in this tutorial  
For this tutorial, we’ll use UModel, Unreal Engine, and UnrealPak.  

**Step 2 – Extracting Textures**  
Open UModel → Browse → Select your game installation directory (example path: `DemonSlayer/APK/Content/Paks`).  
Enable Override Game Detection → Choose Unreal Engine 4.25+ → Platform = PC → Click OK.  
Navigate to Nezuko’s textures: `APK → Content → Art → Model → Plc → P0002_Nezuko → V00 → C00 → Texture`.  
Select `Body_AC` and `Body_DI`.  
Click Export → Choose a folder (e.g., `DemonSlayerMods`).  

**Step 3 – Editing Textures**  
Open exported textures in Photoshop (or any image editor).  
Recolor Nezuko’s pink outfit to yellow.  
Save the modified textures.  

**Step 4 – Rebuilding with Unreal Engine**  
Open Unreal Engine → Create a new Blank Project (e.g., `YellowNezuko`).  
Drag the modified Art folder into Unreal Engine.  
File → Save All.  
File → Cook Content for Windows.  
Wait until cooking finishes.  

**Step 5 – Repacking with UnrealPak**  
Go to `Documents/Unreal Projects/YellowNezuko/Saved/Cooked/WindowsNoEditor`.  
Inside, you’ll find `Content/Art/` with your cooked textures.  
Copy this folder into your UnrealPak working directory under `APK/Content/Art/`.  
Drag this folder into `UnrealPak-with-compression.bat`.  
Your new `.pak` mod is now ready to use in Demon Slayer: Hinokami Chronicles! 🎉

## 🎥 Video Tutorial  

[Link to Texture Modding Tutorial](https://youtu.be/Dyakik31Tfo?si=PxLVNL2KZNnPJrNa)

![Texture_Modding_Tutorial1](https://github.com/user-attachments/assets/ff372cb2-7fa9-45b7-89fa-84a182a879a1)

