When you select a Wwise object from the Wwise Picker, a resource will be created inside `res://Wwise/resources/{WwiseObjectType}`. 
Here, `{WwiseObjectType}` corresponds to folder names like `Event`, `Switch`, `State`, etc.

**Please commit all the resources in these folders.**

You **do not** need to commit `WwiseProjectData.tres` or platform-specific resources (e.g., `Windows.tres`) located inside `res://Wwise/resources`, as these are automatically generated.
