# API Documentation

## DataSerializer

### Properties

`dictionary` DataSerializer.DataStores 
```
A dictionary list of DataStores currently in use.
```

### Methods

[DataStore](https://github.com/DragencryptedSE/JozeniDS-2.0/wiki/_new#datastore) DataSerializer:GetStore([string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) name, [DataStoreOptions](https://developer.roblox.com/en-us/api-reference/class/DataStoreOptions) options) 
```
Gets the data store from DataStoreService.
```

***

`void` DataSerializer:SetRetries([int](https://developer.roblox.com/en-us/api-reference/lua-docs/math) retries, [double](https://developer.roblox.com/en-us/api-reference/lua-docs/math) delay)
```
Sets the number of retries and the time of delay (in seconds) in between retries.
```

## DataStore

### Properties

[GlobalDataStore](https://developer.roblox.com/en-us/api-reference/class/GlobalDataStore) DataStore.GlobalDataStore 
```
The GlobalDataStore currently being used.
```

### Methods

[folder](https://developer.roblox.com/en-us/api-reference/class/Folder), `dictionary`, `variant` DataStore:Get([Player](https://developer.roblox.com/en-us/api-reference/class/Player) plr, [string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) key, [array](https://developer.roblox.com/en-us/api-reference/lua-docs/table) userids, [DataStoreSetOptions](https://developer.roblox.com/en-us/api-reference/class/DataStoreSetOptions) options)
```
Initializes/gets the data store folder for the player. If the folder does not exist, it will make a new one and parent it to the player. 
If the player does not have old data, then PresetPlayerData will be set as the new default data for the player. 
plr:SetAttribute("DataStoreLoaded", folderName: string) is called after the player finishes loading, returns the name of Folder.
```

***

`void` DataStore:Update([Player](https://developer.roblox.com/en-us/api-reference/class/Player) plr, [string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) key)
```
Serializes the folder, then sends it to the Data Store.
plr:SetAttribute("IsSavingData", true) is called first, while DataStore is updating data.
plr:SetAttribute("IsSavingData", false) is called after the DataStore finishes updating data.
```

***

`void` DataStore:CleanUpdate([Player](https://developer.roblox.com/en-us/api-reference/class/Player) plr, [string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) key)
```
Same as DataStore:Update() except it also cleans up debris from ObjectValues.
This is only recommended to use when the player is removing.
plr:SetAttribute("IsSavingData", true) is called first, while DataStore is updating data.
plr:SetAttribute("IsSavingData", false) is called after the DataStore finishes updating data.
```

***

`dictionary`, [DataStoreKeyInfo](https://developer.roblox.com/en-us/api-reference/class/DataStoreKeyInfo) DataStore:Remove([string](https://developer.roblox.com/en-us/api-reference/lua-docs/string) key)
```
Deletes the key associated with this DataStore.
```