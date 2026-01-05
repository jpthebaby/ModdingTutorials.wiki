# 🔄 Character Swap Tutorial – Demon Slayer: Hinokami Chronicles  

Learn how to **swap characters** in Demon Slayer by editing mesh data and repacking game files. 

In this example, we’ll swap **Rengoku** with **Obanai** so you can play as Obanai in battle!  

---

## 🛠 Tools Required  
- **UModel** – For extracting meshes.  
- **Asset Editor** – For editing mesh references.  
- **UnrealPak** – For repacking into `.pak` format.  

---

## 📂 Steps  

1. **Open UModel**  
   - Navigate to:  
     ```
     DemonSlayer/Content/Paks
     ```  
   - Enable **Override Game Detection** → Unreal Engine 4, Select **Unreal Engine 4.25 Plus**, Platform → **PC**.  

      <img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/1%20Demon%20Slayer%201.png" alt="alt" width="800">

   - Save Folder Packages for the **P0012_Rengoku** and **P0015_Obanai** into a dedicated folder (e.g., `CharacterSwap`).  

2. **Copy Mesh Address**  
   - Open **Asset Editor**, import Rengoku’s mesh **(SK_P0012_V00_C02)**, and copy its **Mesh Address** + **File Name**.  
`/Game/Art/Model/Plc/P0012_Kyoujuro/V00/C02/Mesh/SK_P0012_V00_C02`

      <img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/2%20Demon%20Slayer%201.png" alt="alt" width="800">

3. **Modify Obanai’s Files**  
   - Import Obanai’s mesh **(SK_P0015_V00_C00)** into **Asset Editor**.  
   - Replace its **Mesh Address** with Rengoku’s copied address.  
`/Game/Art/Model/Plc/P0015_Obanai/V00/C02/Mesh/SK_P0015_V00_C00`
to 
`/Game/Art/Model/Plc/P0012_Kyoujuro/V00/C02/Mesh/SK_P0012_V00_C02`

      <img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/3%20Demon%20Slayer%201.png" alt="alt" width="800">

      <img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/4%20Demon%20Slayer%201.png" alt="alt" width="800">

   - Scroll down and Change the text before Skeletal Mesh from `SK_P0015_V00_C00` to `SK_P0012_V00_C02`.
   - Rename the Obanai's mesh name **(SK_P0015_V00_C00)** to **(SK_P0012_V00_C02)**.  

      <img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/5%20Demon%20Slayer%201.png" alt="Image 1" width="800">

      <img src="https://github.com/jpthebaby/ModdingTutorials/blob/main/Reference%20Images/6%20Demon%20Slayer%201.png" alt="Image 2" width="800">


   - Save changes.  

4. **Replace & Repack**  
   - Move modified Obanai files into Rengoku’s folder.  
   - Open **UnrealPak Folder**, drag your modified folder into **Unrealpak-with-compression.bat**, and a new **`.pak`** file is created.
   - Place the `.pak` file inside the below folder:  

     ```
     C:\SteamLibrary\steamapps\common\Demon Slayer\APK\Content\Paks\~mods
     ```  

5. **Test In-Game**  
   - Launch Demon Slayer: Hinokami Chronicles.  
   - Select Rengoku → Outfit 2 → You’ll now play as **Obanai** 🎉.  

---

## 🎥 Video Tutorial  
[Link to Character Swap Tutorial](https://www.youtube.com/watch?v=oofZIY5ZYpM)

![Character_Swap_Modding_Tutorial1](https://github.com/user-attachments/assets/6947ffb4-5973-411a-9dd7-58554f16f116)


---
