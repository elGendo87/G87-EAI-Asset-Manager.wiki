Welcome to the [G87] EAI Asset Manager wiki!
# What is this program?
My first goal when I created this program was simple: manage EAI assets — basically just enable or disable them to prevent loading in the game, reducing RAM usage and speeding up load times.<br/>
<br/>
Then (I got a bit cocky) and started adding more features, like creating local copies of mod assets, editing JSON of local assets, and more.<br/>
<br/>
Now I’ve created this monster that lets the user do the following:<br/>
* Enabling and disabling mods and custom assets
* Creating local copies of PDX Mods assets
* Editing local assets via a UI
* Deleting local assets
* Changing local asset categories
* Performing bulk operations on local assets, such as setting UiPriority, Draw Order, and Decal Layer Mask
* Retrieving information about mods and assets
* Installing custom assets via a UI

# Main Window
<img width="900" alt="image" src="https://github.com/user-attachments/assets/898fd2db-411f-4a04-a13b-9f10528a319c" />
1.- EAI MODE: Checking this will enable the EAI view style. All the same type assets will be merged, and also will merge all the categories.<br/>
2.- Subscribed Mods: Select a subscribed mod to manage it. Will load only the Asset Type and Category that have assets in them.<br/>
3.- EAI Local Assets button: Will select Extra Assets Importer (Local Assets) for you in the Subscribed Mods list.<br/>
4.- Asset Type: Decals, NetLanes and Surface selector. Will be available in normal mode or EAI Mode.<br/>
5.- Asset Category: Selector for the asset category. Only will show the available categories for the selected Asset Type.<br/>
6.- InfoBar™: Here you will find information about the mods, the assets and stuff, depending mouse position and selections.<br/>
7.- Item List: Will display all the assets of a given Asset Category. If there aren't any items, will be show empty.<br/>

# Working with assets
<img width="900" alt="image" src="https://github.com/user-attachments/assets/45f6bb55-328a-4512-ad2d-19a24eba740c" />

1.- When you right click in an asset, a context menu will pop up.<br/>
2.- The context menu have different options depending if the asset is from a mod or a local asset.<br/>
3.- When an asset is selected, it will enable the buttons for actions.<br/>
4.- When an asset is selected, it will show quick info about UiPriority, Draw Order and Decal Layer Mask, if is available.<br/>

## Local Assets Context Menu in Normal Mode
<img width="351" height="320" alt="image" src="https://github.com/user-attachments/assets/8981cd1d-e810-4f0b-9ecd-17e395fd4d7c" />

1.- Local assets in normal mode.<br/>
2.- Context menu for local assets, have more options than mods assets.<br/>

## Local Assets Context Menu in EAI Mode
<img width="527" height="422" alt="image" src="https://github.com/user-attachments/assets/b545e877-a423-4c2b-84cc-4d8eb35ba433" />

1.- EAI Mode enabled.<br/>
2.- Local asset selected.<br/>
3.- Local asset context menu.<br/>
4.- Local asset indicator icon: Since EAI Mode merge all asset (from mods and custom) you can identify the local assets with the folder with arrow icon.<br/>