Welcome to the JozeniDS-2.0 wiki!

# Initial Setup
- A folder named "PresetPlayerData" must be present under the `ServerStorage`. This will be used as the default folder for each new player.

## Post Setup
1. Remove all GUIDs with the command bar in Studio using this code below. This is the part where you want to start customizing PresetPlayerData, it can be achieved by adding Value objects and folders within the preset folder. More information about setting up PresetPlayerData can be found [here](https://github.com/DragencryptedSE/JozeniDS-2.0/wiki/General-Information#changing-values). 
```
local HttpService = game:GetService("HttpService")
local ServerStorage = game:GetService("ServerStorage")
local PresetPlayerData = ServerStorage:FindFirstChild("PresetPlayerData")

if not PresetPlayerData then
    PresetPlayerData = Instance.new("Folder")
    PresetPlayerData.Name = "PresetPlayerData"
    PresetPlayerData.Parent = ServerStorage
end

local function setUniqueId(object)
    local aName = "GUID"
    if object:GetAttribute(aName) then
        object:SetAttribute(aName, nil)
    end
end

setUniqueId(PresetPlayerData)
for i, v in pairs(PresetPlayerData:GetDescendants()) do
    setUniqueId(v)
end
```

2. Now that the GUID attributes are cleared from PresetPlayerData, it will need have a new GUID. 
Paste this code into the command bar to add a GUID attribute to PresetPlayerData:
```
local serverStorage = game:GetService("ServerStorage")
local HttpService = game:GetService("HttpService")
local preset = serverStorage:FindFirstChild("PresetPlayerData")

local function checkMatchId(folder)
	local function checkObj(scannedObj, ParaObject)
		if scannedObj ~= ParaObject then
			local guid = scannedObj:GetAttribute("GUID")
			if guid then
				if guid == ParaObject:GetAttribute("GUID") then
					ParaObject:SetAttribute("GUID", HttpService:GenerateGUID(false))
					checkMatchId(ParaObject)
				end
			end
		end
	end
	
	checkObj(preset, folder)
	for i, v in pairs(preset:GetDescendants()) do
		checkObj(v, folder)
	end
end

local function setGuid(folder)
	if not folder:GetAttribute("GUID") then
		folder:SetAttribute("GUID", HttpService:GenerateGUID(false))
		checkMatchId(folder)
	end
end

setGuid(preset)
for i, v in pairs(preset:GetDescendants()) do
	setGuid(v)
end
```

# Changing Values
The Data Serializer 2.0 version allows any Instance to be stored under PresetPlayerData, alongside their attributes.

This script features unrestricted saving, meaning that storing any instance type is possible. This includes: Models, Beams, Full NPCs, Scripts, LocalScripts, MeshParts, Highlight, and everything else featured in the "Insert Object" menu. However, it is recommended `PresetPlayerData` should be treated the same as the [Data Serializer Legacy](https://github.com/DragencryptedSE/JozeniDS-Legacy/wiki#changing-values) version.

Instances supported:
- Everything

Attribute data types supported:
- All data types are supported.

# Limitations
If an object's property is referencing an Instance that will not be saved, it may be referenced to a `cloned` version of the object instead.

Examples of objects with a property referencing an Instance:
- `SurfaceGui.Adornee`
- `WeldConstraint.Part0`
- `Motor6D.Part0`
- `Beam.Attachment1`

For example, if `SurfaceGui` and `SurfaceGui.Adornee` are not within the same `Model`, `SurfaceGui.Adornee` will be cloned to be set as the new `Adornee` for the next time the Player joins the experience. This practice of setting the `Adronee` property is not good because it is referencing to an object of the game rather than the player. To make the `Adornee` officially an object of the Player, `Adornee` should be cloned, then set it as the new `Adornee`.

```
-- example of making a new adornee.
local SurfaceGui

local newAdornee = SurfaceGui.Adornee:Clone()
newAdornee.Parent = SurfaceGui.Adornee.Parent

SurfaceGui.Adornee = newAdornee
```

## Using the Command Bar
PresetPlayerData will be cloned to the Player, however the script is going to think the whole folder is new everytime, therefore it will create a number of `PresetPlayerData` folders within itself depending on the number of times the player rejoins the game. To prevent this, an attribute named "GUID" must be set on `PresetPlayerData` and its descendants. This is possible using the command bar. 

Setting GUIDs during a live game will not be necessary because this script will set the GUIDs on objects automatically. A live game is when the client is playing the game.

Set GUIDs:
```
local serverStorage = game:GetService("ServerStorage")
local HttpService = game:GetService("HttpService")
local preset = serverStorage:FindFirstChild("PresetPlayerData")

local function checkMatchId(folder)
	local function checkObj(scannedObj, ParaObject)
		if scannedObj ~= ParaObject then
			local guid = scannedObj:GetAttribute("GUID")
			if guid then
				if guid == ParaObject:GetAttribute("GUID") then
					ParaObject:SetAttribute("GUID", HttpService:GenerateGUID(false))
					checkMatchId(ParaObject)
				end
			end
		end
	end
	
	checkObj(preset, folder)
	for i, v in pairs(preset:GetDescendants()) do
		checkObj(v, folder)
	end
end

local function setGuid(folder)
	if not folder:GetAttribute("GUID") then
		folder:SetAttribute("GUID", HttpService:GenerateGUID(false))
		checkMatchId(folder)
	end
end

setGuid(preset)
for i, v in pairs(preset:GetDescendants()) do
	setGuid(v)
end
```

Remove GUIDs:
```
local HttpService = game:GetService("HttpService")
local ServerStorage = game:GetService("ServerStorage")
local PresetPlayerData = ServerStorage:FindFirstChild("PresetPlayerData")

if not PresetPlayerData then
    PresetPlayerData = Instance.new("Folder")
    PresetPlayerData.Name = "PresetPlayerData"
    PresetPlayerData.Parent = ServerStorage
end

local function setUniqueId(object)
    local aName = "GUID"
    if object:GetAttribute(aName) then
        object:SetAttribute(aName, nil)
    end
end

setUniqueId(PresetPlayerData)
for i, v in pairs(PresetPlayerData:GetDescendants()) do
    setUniqueId(v)
end
```

## MeshParts and Scripts
MeshParts, Scripts, and SurfaceAppearance can persist, but they need to be present within the `ServerStorage` service.

* For scripts to save, the name must match with the one in ServerStorage.
* MeshParts and SurfaceAppearances must have matching copies containing the same Properties as the one in ServerStorage. Name will not matter.

## Deprecated Objects
Deprecated objects are objects that are no longer being maintained by Roblox engineers. These objects are supported in this script, but certain objects may not fully persist, meanining that there are certain properties of deprecated objects that may not save.

# Read and Write Requests Info
Roblox's Data Stores offer a limited amount of Read and Write requests within an experience, therefore it is important to know when this script is requesting to read and write.

- Player Joining, will read once.
- Player Leaving, will read and write once.
- If AutoSave is `true`, every `interval` will read and write.

# Other Uses

## Retrieving Data Folder
After DataStore:Get() is called, it will set an attribute named "DataStoreLoaded" to the `Player` containing the name of the `Folder` that is parented to the Player. This example shows how to retrieve the PlayerData folder from the Player:
```
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(Player)
    --check if data store loaded
    if not Player:GetAttribute("DataStoreLoaded") then
        Player:GetAttributeChangedSignal("DataStoreLoaded"):Wait()
    end
    
    --find Player Data folder
    local PlayerData = Player:FindFirstChild(Player:GetAttribute("DataStoreLoaded"))
end)
```

## Making a Save Icon
While the Player's data is saving, `Player:GetAttribute("IsSavingData")` will be set to `true`, then `false` when it finishes saving data on the Player. 

How to use this in code:
```
local Players = game:GetService("Players")
local Player = Players.LocalPlayer

Player:GetAttributeChangedSignal("IsSavingData"):Connect(function()
    local isSaving = Player:GetAttribute("IsSavingData")
    if isSaving then
        -- do something with icon
    else
        -- stop icon
    end
end)
```

# Do I need to update this script?
If you only care about the basic needs, then no. Although, this repository will still be maintained to support newer object classes Roblox may add in the near future.