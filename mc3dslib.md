# Importing the Library:
```py
import mc3dslib

from mc3dslib import CoolestClassName

import mc3dslib as m3
```

# Class Systems:
- We currently only have 1 class-based system that works with MC3DS's Blang Files.

## BLANG Conversions:
### Initializing the Input File:
```py
input_file_path = mc3dslib.BlangFile().open(".\\en_GB.json") # Initialzation of Example File (can be *.blang or *.json).
```
### Converting from JSON to BLANG:
```py
blang_file = mc3dslib.BlangFile().fromJson(input_file_path) # 'input_file_path' has to be a *.json file.
```
### Converting from BLANG to JSON:
```py
blang_file = mc3dslib.BlangFile().open(input_file_path) # 'input_file_path' has to be a *.blang file.

output_path = ".\\" # Any Valid Path can go here for Output
blang_file.toJson(output_path)
```
## Create Directories:
- Creates Directories for World Conversions.
```py
m4 = mc3dslib.make_mcworld_struct()
m4.make_dirs()
```

# Converting Worlds:
- Currently this is a "beta" feature and is subject to be included or removed in the first "release" version of this Module.
### Attempt to Automatically convert 3DS to Bedrock:
```py
folder_path = ".\\LoCity\\OliverDIMC" # PATH needs to be pointing to folder where 'level.dat' is located along with world data.
world_icon_path = ".\\world_ico.png" # Is not required for save conversion.

mc3dslib.convert_save(folder_path, world_icon_path)
```
### Convert World VDB Files:
```py
folder_path = ".\\LoCity\\OliverDIMC\\db\\vdb"
console2bedrock_vdb(folder_path)
```
### Convert World CDBFiles:
```py
folder_path = ".\\LoCity\\OliverDIMC\\db\\cdb"
optional_offset = 0x80 # as it's name suggests, this is optional or required in some circumstances.

console2bedrock_cdb(folder_path, optional_offset)
```