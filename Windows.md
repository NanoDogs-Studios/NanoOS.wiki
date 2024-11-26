Windows is what Apps use to show things to the user.

### `WindowAssociations`
the WindowAssociations class is a mini-class used for storing things like the Associated App of the window, which is then used for the taskbar and others.

```cs
public class WindowAssociations : MonoBehaviour
{
    public AppAsset associatedApp;
}
```

# Window Buttons
The window buttons (like Close, Fullscreen and Minimize) are within a class called `ButtonBehaviours`:
## Closing Logic
```cs
public void Close()
{
    Destroy(Window);
    Debug.Log("Closed " + Window.name);
}
```

## Fullscreen Logic
```cs
Not Implemented yet :(
```

## Minimize Logic
```cs
public void Minimize()
{
    Window.SetActive(false);
    Debug.Log("Minimzed " + Window.name);
}
```