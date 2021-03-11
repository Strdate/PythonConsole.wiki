You can import your own .py files that are located in these folders:

* Your current workspace
* In the `\imports` subfolder of your current workspace
* In the `\examples` subfolder of your current workspace (Warning: do not edit and save code of the example scripts, as it will be overridden on the next mod load)
* In `C:\Program Files (x86)\Steam\steamapps\common\Cities_Skylines\SkylinesRemotePython\imports` (or wherever is your game installed)

#### Example:
Contents of `C:\Program Files (x86)\Steam\steamapps\common\Cities_Skylines\SkylinesRemotePython\imports\my_own_import.py`:
```
def abc():
  return 11
```

Your in-game script:
```
from my_own_script import abc

print( abc() )

# Output: 11
```