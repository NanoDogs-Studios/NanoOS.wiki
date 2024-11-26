Hey! This guide will help you create an app using NanoOS.

## Prerequisites
1. NanoOS Unity Project
This requires you to download/clone this repo, and open the "NanoOS" folder in Unity Hub, using `Unity 6000.0.26f1`

2. Slight knowledge of Unity

that's it.

# Step-By-Step Guide
## 1. Open the App Builder
At the top of your Unity Editor, Click `NanoOS`.

![image](https://github.com/user-attachments/assets/021a103e-e19e-4928-a82d-84844eac89f2)

Then Click `App Builder`.

![image](https://github.com/user-attachments/assets/a91c4dce-d888-40d5-aee1-52943a866a40)

A window like this will appear:

![image](https://github.com/user-attachments/assets/9b801e10-aeab-45eb-b51f-f11ca53f2820)

## 2. Fill out the Information

ensure you use a [Texture2D](https://docs.unity3d.com/ScriptReference/Texture2D.html) when importing an icon.
Then hit "Create App", this will create a new AppAsset in the `Project` window.

![createApp](https://github.com/user-attachments/assets/469ceeda-eebf-4fbc-ad7d-236f2ceb60bb)

## 3. Customizing
This is the fun part!

click on the AppAsset that you have just created and Find the Inspector Window, 

![image](https://github.com/user-attachments/assets/d5b9bd09-d1e9-450d-90c1-9bfa26fc0a36)

you will see something like this.
You may tweak the values to your liking.
now, open the `Scenes` folder in the `Project` window
`Right Click > Create > Scene > Scene`
Call it whatever you desire
Open it, then Right-click on the `Hierarchy` Window and then `UI`, `Canvas`.
go back to the `Project` window, go back to `Assets` then go to `NanoOS`, `Assets`, `Built-In`, `Windows`, and Drag and Drop the `WindowTemplate` into your Canvas in the `Hierarchy` window.
Scroll out until you see the Window.
You may customize this to your liking, just be sure not to remove any components from the whole window, and make sure you do not put objects underneath the Topbar Object.
here is a tutorial video to get you started with Unity UI


![WindowMaking](https://github.com/user-attachments/assets/5e6dbd66-0419-46d1-849e-17a56a21b3a7)

4. Attaching it to the OS
This is extremely simple, first, you will need to rename your Window, then drag it into the `NanoOS`, `Assets`, `Custom`, and `Windows` folder.
Then, go back to `Assets` (or where you put your AppAsset) and Drag that Prefab that you just made into the `Window Prefab` box. here's a tutorial video on how to do this.

![SetWindow](https://github.com/user-attachments/assets/2d7603b1-9b41-49ce-b92e-0ca3b8553519)

Lastly, Attaching it. This is very easy! First, go to the `OS` Scene, next Click `OS Canvas` and click the `+` under the `Apps` heading on the OS Manager Component, and drag in your App Asset.

![assign](https://github.com/user-attachments/assets/f47084fb-b34b-45bd-a381-793140f6254e)

Now you have your own app! Even if you change the prefab (do not change it in the scene you created before, double-click your prefab to open it in prefab edit mode), the window will change automatically.

