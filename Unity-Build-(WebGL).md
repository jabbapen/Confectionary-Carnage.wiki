We'll briefly go over how to install the Unity Editor, open the game portion of our repository in the editor, and build the game for WebGL.

# 0: Install Unity Engine
Go to the [Unity Game Engine Website](https://unity.com/download) and install Unity Hub. Then, on the `Installs` tab, click `Install Editor`, and locate either `2022.3.49f1` under Archive, or the newest `2022.3.XX` LTS release.

After installing the Unity Editor, open [game](https://github.com/jabbapen/Confectionary-Carnage/tree/main/game) folder in the cloned repository as a Unity Project by going to the `Projects` tab of Unity hub and adding the folder as a project.

# 1: Install WebGL Build Support
In addition to the editor, the WebGL build module essentially compiles the Unity project into a game runnable on your browser.
In the Unity Hub, go to `Installs`, click on `Add Modules`, and select `WebGL Build Support`.
![image](https://github.com/user-attachments/assets/6f89e288-aa6d-4ee1-8ddf-8fa315884fca)

# 2: Open Project and Apply Build Settings
Open the "game" project from Unity Hub, and in the top ribbon menu, open `Files` > `Build Settings`. Find the WebGL section of the menu. 
![image](https://github.com/user-attachments/assets/3ba27cc8-a32e-49cf-a869-06163eba5d70)
![image](https://github.com/user-attachments/assets/a01300ae-c4f9-449c-ae59-60523a9467bf)
## Recommended Settings
* WebGL: Code Optimization - Speed
* Resolution and Presentation: WebGL Template - Minimal
* Publishing Settings: Compression Format - Disabled

# 3: Build and Run!
Hit the Build and Run button, and wait. Built files should appear in `game/Build/WebGL`, and the game should open in a new tab on localhost.