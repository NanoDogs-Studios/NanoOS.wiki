`Utils` or known in the backend as `NanoOS.Utils` are a set of utility functions that provide additional help when creating in NanoOS.

## GameObject `GetOSCanvas`
###  - Gets the OS Canvas via Name, if that fails, then it uses tag.
```cs
public static GameObject GetOSCanvas()
{
    GameObject canvas = GameObject.Find("OS Canvas");
    if(canvas == null)
    {
        canvas = GameObject.FindGameObjectWithTag("OS Canvas");
        if(canvas == null)
        {
            Debug.LogError("Could not find OS Canvas in Scene, verify it is present in the currently loaded scene. Returning null.");
            return null;
        }
        else
        {
            return canvas;
        }
    }
    else
    {
        return canvas;
    }
}
```

## GameObject `GetDesktop`
###  - Gets the Desktop `GameObject` using `GetOSCanvas()` and `transform.Find()`
```cs
public static GameObject GetDesktop()
{
    GameObject desktop = GetOSCanvas().transform.Find("Desktop").gameObject;
    if (desktop == null)
    {
        Debug.LogError("Could not find Desktop in OS Canvas, verify it is present in the OS Canvas. Returning null.");
        return null;
    }
    else
    {
        return desktop;
    }
}
```

## Texture2D `TextureField`
###  - Creates a Texture field using `GUILayout`
```cs
public static Texture2D TextureField(string name, Texture2D texture)
{
    GUILayout.BeginVertical();
    var style = new GUIStyle(GUI.skin.label);
    style.alignment = TextAnchor.UpperCenter;
    style.fixedWidth = 70;
    GUILayout.Label(name, style);
    var result = (Texture2D)EditorGUILayout.ObjectField(texture, typeof(Texture2D), false, GUILayout.Width(70), GUILayout.Height(70));
    GUILayout.EndVertical();
    return result;
}
```