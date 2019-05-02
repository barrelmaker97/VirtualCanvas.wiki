# Building and Deploying
In order to run these projects, you will need both Unity and Visual Studio. If you've got those, then you're all set, just follow these steps:

### Export to Visual Studio
1. Open Unity, click **Open**, navigate to the project you'd like to open, and click **Select Folder**
2. In Unity, go to **File > Build Settings**
3. In Build Settings, make sure there is a scene listed in **Scenes to Build**
4. Change **Platform** to **Windows Store** and click **Switch Platform**
5. Under **Windows Store**, ensure **SDK** is **Universal 10**
6. For **Target Device**, select **Hololens**
7. **UWP Build Type** should be **D3D**
8. **UWP SDK** should be **Latest Installed**
9. **Build and Run on** should be **Local Machine**
10. Check **Unity C# Projects** under Debugging
11. Click **Build**
12. When Unity is done building, a Windows File Explorer window will appear
13. In the file explorer, click **New Folder** and name the folder **App**
14. Open the **App** folder in the file explorer and open the generated Visual Studio solution

### Compile and Deploy
1. Using the top toolbar in Visual Studio, change the target from **Debug** to **Release** and from **ARM** to **X86**
2. Click on the arrow next to the **Local Machine** button, and change the deployment target to **Remote Machine**
3. Enter the IP address of your Hololens and change **Authentication Mode** to Universal (Unencrypted Protocol)
4. Click **Debug > Start without debugging**
5. The first time you deploy to your HoloLens from your PC, you will be prompted for a PIN. Follow the **Pairing** instructions below

### Pairing
The first time you deploy an app from Visual Studio to your HoloLens, you will be prompted for a PIN. On the HoloLens, generate a PIN by launching the Settings app, go to **Update & Security > For Developers** and tap on **Pair**. A PIN will be displayed on your HoloLens; type this PIN in Visual Studio. After pairing is complete, tap **Done** on your HoloLens to dismiss the dialog. This PC is now paired with the HoloLens and you will be able to deploy apps automatically.

### Additional Documentation
If you're having trouble, check out Microsoft's Documentation on [Using Visual Studio](https://developer.microsoft.com/en-us/windows/mixed-reality/using_visual_studio) or [Deploying to Hololens](https://developer.microsoft.com/en-us/windows/mixed-reality/holograms_100#chapter_6_-_build_and_deploy_to_device_from_visual_studio)