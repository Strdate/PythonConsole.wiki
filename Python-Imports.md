You can import your own .py files that are located in these folders:

* Your current workspace
* In an `\imports` subfolder of your current workspace
* In `C:\Program Files (x86)\Steam\steamapps\common\Cities_Skylines\SkylinesRemotePython\imports` (or wherever is your game installed)

#### Example:
Contents of `C:\Program Files (x86)\Steam\steamapps\common\Cities_Skylines\SkylinesRemotePython\imports\my_own_import.py`:
```
def abc():
  # Something
  return 11
```

Your script:
```
from my_own_script import abc

print( abc() )

# Output: 11
```