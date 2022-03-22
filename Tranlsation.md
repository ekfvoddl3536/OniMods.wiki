# Mod Translation
### STEP 1. Load MOD  
***(If you have already loaded the MOD more than once, you can skip this step)***  
  
First of all, you must load the MOD you want to translate at least once.  
Once the MOD is loaded, a txt file is created in the directory where the MOD DLL is located.  
![IMG_01](https://drive.google.com/uc?export=view&id=1fPuk88hy9QYL_PxyClVidcvBcy5WRQlg)  
  
The txt file contains the `UUID` and `Strings` used by MOD.  
And the encoding of the txt file is `UTF-16LE`, as the name suggests.  
(Even if you modify the txt file, the changes will not be applied to the MOD)  

### STEP 2. Create a translation MOD
Let's look at UUID and Strings of `Advanced Generators+ V2.0` MOD as an example.  
![IMG_02](https://drive.google.com/uc?export=view&id=1qlT1PyVC5sRcV-Bfucdp3cMxwXXEc_eH)  
  
`#` The line that starts with a letter is an annotation. It's not used in real games, so you can ignore it when translating text.  
In the picture above, you can see the `UUID` value and four `Strings`.  

  
Now open Visual Studio and create a new C# Library project targeting `.NET Framework 4.7.1`.  
Basically, it is almost the same as normal MOD development, but the required game files and libraries are different.  
A very accurate informal modding guide is **[here](https://github.com/Cairath/Oxygen-Not-Included-Modding/wiki/Introduction#your-first-mod)**  
  
The required game files and libraries are as follows:  
 * `0SuperComicLib.ModONI.dll`
 * `Assembly-CSharp.dll`
 * `0Harmony.dll`
  
Follow the steps below to complete the translation MOD development:  
1. Open the generated `Class1.cs` file or create a new one. And rename the class to `MyFirstTranslateMod`  
2. Add the `using SuperComicLib.ModONI;` line and `using System;` line at the top
3. Add `: ModLocalization` to the right of the `MyFirstTranslateMod` (Derive from `ModLocalization`)
4. Create a default constructor and call the parent constructor with the `UUID` value of the MOD you want to translate the text into
   * For example, `Advanced Generators+ V2.0` (UUID: `e75e01c8-6e42-4d8a-a395-c785040d24a7`)
5. Override the `MainLanguage` and returns the main types of languages used in text translation.
   * `Unspecified` is considered English.
6. Override the 'OnInitialize()' and assign translated texts to the `texts_` field
7. Create a new `.cs` file or define a new class. And rename the class to `ModLoading`
8. Make `ModLoading` derive from `KMod.UserMod2` and override `OnLoad(HarmonyLib.Harmony harmony)`
9. Finally, add `new MyFirstTranslateMod();` to the `OnLoad`
  
`Advanced Generators+ V2.0` English translation MOD source code example:  
![IMG_03](https://drive.google.com/uc?export=view&id=1yujifKJEnkOfP72rb0oXNMFrHUZGdSBI)
  
_[**NOTICE**] The compiled translation MOD DLL must be located in the same directory as `0SuperComicLib.ModONI.dll`_  
![IMG_04](https://drive.google.com/uc?export=view&id=1Arbcz9rDlCH0X7pH_RJ15Wqxv_fgKqrO)
  
### STEP 3. Apply & Testing
Translated MOD must be loaded before MOD that use the original texts.  
![IMG_05](https://drive.google.com/uc?export=view&id=1IcCUQTzsc3rEWXLFFpIShvnZ0-Amb3yq)  
  
If it is applied without any problems, the following translated text will be applied to the game:   
![IMG_06](https://drive.google.com/uc?export=view&id=1GyqY0YFIrQy7vOkFeLeg-rs3CMfKUWd9)  