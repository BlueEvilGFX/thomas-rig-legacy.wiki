## Custom Properties in UI
<img width="228" height="36" alt="image" src="https://github.com/user-attachments/assets/6144e660-37a1-4995-940c-ce4e629d4240" />

Custom properties normally have to be accessed on the bone or object where they were created. In this rig, however, you can display them directly in the rig UI. Only a few steps are required:

1. Create your custom properties. The recommended place is the dedicated user properties bone, which can be unhidden using the **bone** toggle next to the empty data‑block selector.
2. Open the custom property display using the triangle button. Here will all properties on this bone be listed.
3. (Optional) Add a custom display script to format the properties in the UI.

## Using a Custom UI Script
A custom formatted UI requires a small Python script. Start by creating a new text datablock in Blender’s Text Editor. Then assign this text block in the “Custom UI” field (shown in the image above). The script inside this text block controls how your custom properties are displayed.

The following variables are available inside the script:
- `layout` - the default layout
- `box` - a boxed layout (recommended)
- `context` - the current Blender context
- `rig` - a reference to the active rig selected in the rig selector
- `user_props` - a reference to the user properties bone

The **first line** of the script must contain:
```python
# PYTHON
```
Without this line, the extension will not execute the script.

For more information on available UI elements and layout functions, see Blender's UI API (`bpy.types.UILayout`) in the official documentation: <https://docs.blender.org/api/current/bpy.types.UILayout.html>

## Example Script

```python
# PYTHON

box.label(text="This is a label")   # Display a simple label

box.prop(user_props, '["prop"]')    # Display a custom property from the user props bone

box.prop(rig.data, "pose_position") # Display a rig property

```

> [!CAUTION]
> Only open or execute rigs you trust when using this feature. Custom UI scripts can contain malicious code if created by untrusted users.