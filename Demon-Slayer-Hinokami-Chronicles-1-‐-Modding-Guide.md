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
   - Enable **Override Game Detection** → Select **Unreal Engine 4.25 Plus**, Platform → **PC**.  
![alt](url)
   - Save Folder Packages for the **P0012_Rengoku** and **P0015_Obanai** into a dedicated folder (e.g., `CharacterSwap`).  

2. **Copy Mesh Address**  
   - Open **Asset Editor**, import Rengoku’s mesh **(SK_P0012_V00_C02)**, and copy its **Mesh Address** + **File Name**.  
`/Game/Art/Model/Plc/P0012_Kyoujuro/V00/C02/Mesh/SK_P0012_V00_C02`

3. **Modify Obanai’s Files**  
   - Import Obanai’s mesh **(SK_P0015_V00_C00)** into **Asset Editor**.  
   - Replace its **Mesh Address** with Rengoku’s copied address.  
`/Game/Art/Model/Plc/P0015_Obanai/V00/C02/Mesh/SK_P0015_V00_C00`
to 
`/Game/Art/Model/Plc/P0012_Kyoujuro/V00/C02/Mesh/SK_P0012_V00_C02`
   - Scroll down and Change the text before Skeletal Mesh from `SK_P0015_V00_C00` to `SK_P0012_V00_C02`.
   - Rename the Obanai's mesh name **(SK_P0015_V00_C00)** to **(SK_P0012_V00_C02)**.  
   - Save changes.  

4. **Replace & Repack**  
   - Move modified Obanai files into Rengoku’s folder.  
   - Open **UnrealPak**, drag your modified folder, and create a new `.pak` file.  
   - Place the `.pak` file inside:  

     ```
     DemonSlayer/Content/Paks/~mods
     ```  

5. **Test In-Game**  
   - Launch Demon Slayer: Hinokami Chronicles.  
   - Select Rengoku → Outfit 2 → You’ll now play as **Obanai** 🎉.  

---

## 🎥 Video Tutorial  
[![Character Swap Tutorial](https://img.youtube.com/vi/Dyakik31Tfo/0.jpg)](https://www.youtube.com/watch?v=Dyakik31Tfo)  


## ⚠️ Notes  
- All builds require **Visual Studio** installed.  
- Always create **separate mod projects** for each engine/game to avoid conflicts.  

---
