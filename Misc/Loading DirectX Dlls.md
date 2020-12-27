# Loading DirectX DLL's
Because of the nature of the loaders used by Hedge Mod Manager hacks that stub DirectX cannot be loaded directly (Ex. ReShade, SMAA Injector) these hacks must be loaded as a mod.

## Table of Contents

- [Step One](#step-one:-creating-the-mod)
- [Step Two](#step-two:-filling-out-details)
- [Step Three](#step-three:-setting-up-the-files)

<br>

### Step One: Creating the mod
---
First of all, create a mod from Hedge Mod Manager. On the main application interface, click on "Add Mod", then on the next window, select "Making one (for developers!)" and click "OK".

<br>

### Step Two: Filling out details
---
For this step, the following fields have to be filled for the mod to function.
- DLL File
- Title

For the DLL File field write the file name of the dll, for this example the name is d3d9.dll.

The title field is used by Hedge Mod Manager to display the mod name, use whatever preferred. This example will simply use "ReShade".

After filling out the details the edit page should look somewhat like this:

![image](https://raw.githubusercontent.com/wiki/thesupersonic16/HedgeModManager/Misc/Images/DxModFillPage.png)

Once the details of the mods are filled click "OK".

<br>

### Step Three: Setting up the files
---

After creating the mod from Hedge Mod Manager, open the folder containing the mod and copy the dll file referenced earlier and it's dependencies to the mod folder.

After everything is done the mod folder should look like this:

![image](https://raw.githubusercontent.com/wiki/thesupersonic16/HedgeModManager/Misc/Images/DxFolderImage.png)

Now, just enable the mod from Hedge Mod Manager and see if the mod works.

The mod created from this example can be downloaded [here](https://raw.githubusercontent.com/wiki/thesupersonic16/HedgeModManager/Misc/Files/ReShade.zip).