Windows is what Apps use to show things to the user.

## `WindowAssociations`
the WindowAssociations class is a mini-class used for storing things like the Associated App of the window, which is then used for the taskbar and others.

```cs
public class WindowAssociations : MonoBehaviour
{
    public AppAsset associatedApp;
}
```