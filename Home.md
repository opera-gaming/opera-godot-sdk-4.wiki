This repository contains the code for the plugin which allows to register games on GX.Games and upload them. It also contains some simple game code for testing the plugin.

The plugin is written for Godot 4.3 dev 5 Standard. Note that the .NET version of the editor does not support export for Web.

# Installing Godot and locating export templates

You need to install Godot version 4.3 dev 5 or higher. Here is the link to download Godot 4.3 dev 5: https://godotengine.org/download/archive/4.3-dev5/. Note that you need "Standard" version, not ".NET":

![322467001-19f0fdc2-a596-4b37-9066-e2a92b0bb5d6](https://github.com/user-attachments/assets/4bb17b01-0a5e-4d2b-b928-6018639e101f)

Install and open Godot. Go to "Editor -> Manage Export Templates". Keep the default settings and click "Download and Install":

![322479497-767b9759-57af-4c87-8459-1b9b7d0681ed](https://github.com/user-attachments/assets/2bc8e4d0-fb39-438b-ad34-12ec3eab097b)

This step is necessary, otherwise you would not be able to build a project and would get an error about missing error templates.

# Plugin Installation

Download this repository.

Open the folder with your own project. Copy the folder `addons` from this package into your project. If you already use other packages you should copy the folder `addons\opera_sdk` into the folder `addons` inside your own project:

![357381796-af0439f9-782b-4382-8289-9a8c018bf479](https://github.com/user-attachments/assets/fe3c54b5-bb03-49a6-8766-f1f56e454893)

To enable the plugin, open Project > Project Settings at the top of the editor then go the Plugins tab. You should see it in the list of plugins. Click the "On" checkbox to enable the Opera plugin:

![322463296-6b48c7e6-36e6-4f92-93d5-84dfe1c21ba0](https://github.com/user-attachments/assets/a88438d2-d6e3-4dd8-8ec9-17f00660f121)

Now you can see the new panel "GxSettings" on the right:

![357382318-7d88ec26-2072-4fa5-b582-704899b9150a](https://github.com/user-attachments/assets/d7ff1c86-eb1f-4292-9858-e6d6c9340ff3)

You will see the message box which proposes to reload the project. It is necessary to apply the changes in the export presets. You may agree or make it later manually. To reload the project manually, go to "Project -> Reload Current Project":

![325669632-6bc8c6b0-7235-4c2a-99ec-9a8a51d37784](https://github.com/user-attachments/assets/3408f679-7a2a-4075-9a18-e942403c842d)

# Uploading a new game to GX.Games

You need to authorize on GX.Games to fetch all the data from the cloud. Click "Update". You will be authorized, and the data will be downloaded for you.

Let's upload your project as the new game. First, enter the name in the field "Game Name". Then, select the group which will own your game. You may select it from the dropdown list "Select Group":

![357382505-43da07be-7b93-4e5d-89e5-49780f586c98](https://github.com/user-attachments/assets/b105615f-52bf-4c9e-bcd6-b32f5aac7e09)

_Optional step:_ you may press "Register on GX.Games". It will only register the game without uploading the bundle to the cloud. It's not necessary because it will be done automatically during the next steps.

Now you need to export the project. Go to Project -> Export...:

![357382711-493c0511-94c5-47f5-b00c-03225c425cca](https://github.com/user-attachments/assets/b10293e9-8a3d-48fb-bbc0-4a487daf90b9)

You will see the export window. In the left panel, select "Opera GX" preset:

![325670308-8eb99d43-fa64-4cd4-a47f-5b0f3553ee61](https://github.com/user-attachments/assets/1fb02a1f-951f-43a9-9d06-79585c5168dc)

If you do not see it, make sure that you reloaded the project after the plugin installation.

Press "Export Project". You will need to enter the name of the main page file. Please verify that it is `index.html`. A main file with another name is not correct and such a bundle will be declined before uploading.

![357382891-91c705ef-985b-4b29-a5dc-c7163fd10233](https://github.com/user-attachments/assets/e0366d89-92c2-4c81-9344-ff07cf2ba47b)

Press "Save". Godot will build your project for Web. If it is successful you will be prompted to upload it to GX.Games. Press OK:

![357383138-fa090530-1f91-4f27-a199-ab4c13407da4](https://github.com/user-attachments/assets/dfbc0d7b-035e-4145-b9e2-81fcf1493fe3)

You will be informed by the message box whether the uploading was successful or failed. If it failed, the errors will be logged in the console.

# Uploading an existing game to GX.Games

The process is similar. But before exporting the project you need to select it from the "Select Game" dropdown list in GXSettings tab:

![357383305-d5078412-455b-46ba-acbb-b70f1b5b0f80](https://github.com/user-attachments/assets/5cf71f46-a588-49de-bae1-ab56b2f6056c)

Note that the most of the settings will be blocked. It is not allowed to change the game's parameters from the game editor (e.g., name, group etc). But it may be done in the browser. You can click "Edit game on Opera" to go to the game's settings page:

![357383637-01b94b85-5630-4abf-ab33-a6947b276754](https://github.com/user-attachments/assets/cc4151d0-f3e1-473c-994c-b0ca524dee90)

# Uploading a game to GX.Games as a zip-archive

There is an option to pack a game into a .zip archive and to upload it via the web interface of [the dev portal](https://dev.gx.games/games), without the need to authorize in Godot. Please note that you still need to use this SDK to prepare the archive by following the steps below. A standard HTML5 build is not compatible with GX Games.

First, you need to export the project. Go to Project -> Export...:

![357382711-493c0511-94c5-47f5-b00c-03225c425cca](https://github.com/user-attachments/assets/b10293e9-8a3d-48fb-bbc0-4a487daf90b9)

You will see the export window. In the left panel, select "Opera GX" preset:

![325670308-8eb99d43-fa64-4cd4-a47f-5b0f3553ee61](https://github.com/user-attachments/assets/1fb02a1f-951f-43a9-9d06-79585c5168dc)

If you do not see it, make sure that you reloaded the project after the plugin installation.

Press "Export Project". You will need to enter the name of the main page file. Please verify that it is `index.html`. A main file with another name is not correct and such a bundle will be declined before uploading.

![357382891-91c705ef-985b-4b29-a5dc-c7163fd10233](https://github.com/user-attachments/assets/e0366d89-92c2-4c81-9344-ff07cf2ba47b)

Press "Save". Godot will build your project for Web. If it is successful you will be prompted to upload it to GX.Games. Press Cancel (we'll use the web interface instead):

![357383138-fa090530-1f91-4f27-a199-ab4c13407da4](https://github.com/user-attachments/assets/dfbc0d7b-035e-4145-b9e2-81fcf1493fe3)

Navigate to the folder you selected previously for the exported project.

Create a zip archive and upload it to the dev portal. Please make sure that the new zip archive contains the file index.html in its root, not in the subfolder!

Navigate to [the dev portal](https://dev.gx.games/games), create a page for your game if it does not exist yet and upload the archive.

# Notes for the plugin developers

Just download this repository, open this project and start working. The repository contains the very basic project for testing. It is a good idea to commit changes in "addons" folder only if it is not absolutely necessary to commit something else. 

When you pull the project for the first time, there could be errors on the very first start: https://github.com/opera-gaming/opera-godot-sdk-4/wiki#errors-on-opening-the-sdk-project-on-mac.

Also, the editor may silently crash on opening scene `GxSettings.tscn`. It started after I switched from version 4.2.1 to 4.3-dev5, the same happens in 4.3-dev6 as well. If you need to edit this scene, disable the plugin in the project settings. Looks like an editor's bug.

# Known issues

## Errors on opening a newly downloaded project with enabled plugin

If you open the project with SDK itself, there could be problems on the first start. If you open it for the first time you may get a ton of errors like this that Godot cannot find the types:

![322476604-6a3cd611-e373-4262-8bfc-deaf3ff9e6e4](https://github.com/user-attachments/assets/2b3b5b4e-f15a-467c-aa0f-8931cdc405f4)

Just restart the editor and the errors will be gone. It was investigated and it looks like a problem inside the engine.

## Browser hotkeys suppressing
Godot games suppress the most of the hotkeys. But there are two combinations (or maybe more) which are protected from disabling. This is `Ctrl+W` and `Ctrl+Shift+W` which close the tab and the browser correspondingly. There is a way to disable them, but this method requires to show the warning popup which is also not acceptable. So it looks like the only way to disable them is to rearrange these key combinations in the browser itself, and it should be done by the user. As for Opera GX, it is possible to rearrange the hotkeys directly in the browser settings. 

These hotkeys are not invoked in the fullscreen mode so it's not a problem here.
