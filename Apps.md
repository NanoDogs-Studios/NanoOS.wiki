Apps in NanoOS are split into three:
1. `AppAsset`
2. `App`
3. `AppBehaviour`

# `AppAsset`
App Assets or as they are referred to within the backend, `AppAsset`, is a Unity `ScriptableObject`, which holds the following information about an app:
- AppName `(public string)`
- AppVersion `(public string)`
- AppDescription `(public string)`
- Icon `(public Texture2D)`
- WindowPrefab `(public GameObject)`

This Script is also responsible for spawning a Window using `WindowPrefab`

# `App`

# `AppBehaviour`

# `NanoOS.Editor.AppBuilder`
The AppBuilder is a wizard within the Unity Editor used for modders/anyone who is creating in NanoOS to create apps.