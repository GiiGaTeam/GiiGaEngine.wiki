![ResourseManager](https://github.com/user-attachments/assets/308f826a-dc26-462f-9eda-186f37ba820d)

```
@startuml

skinparam maxmessagesize 110

actor "User" as user
participant "EditorUI" as eui
participant "Resource Manager" as rm
participant "File format loader" as ffl
participant "Resource Registry" as rr

note over ffl
  File format loader is Assimp,
  DX Texture loader, stb,
  Material loader etc.
end note

user -> eui : ImportAsset

note left /'across'/
  **ImportAsset** can be menu bar
  or content browser context browser entries
end note

eui -> rm : ImportAsset(pathSaveTo, pahtLoc)

rm -> ffl : ImportAsset(pahtLoc)

ffl --> rm : content obj with dep. paths

rm -> rm : copy asset to pathSaveTo

rm -> rm : create meta file for main asset

loop every dep asset
  rm -> rm : ImportAsset(pathSaveTo, depAssetLoc)
  rm -> rm : create meta file for dep asset
  rm -> rm : write meta ref from main to this
  rm -> rm : write dep asset to main asset meta table
end

user -> eui : Place asset on scene or etc
note left /'across'/
  this could be done via 
  scene dragDrop, assign asset to comp
end note

eui -> rm : LoadAsset(inProjectPath)

rm -> rr : duplicateLoadCheck(inProjectPath)

rr --> rm : OK load

rm -> ffl : ImportAsset(inProjectPath)

ffl --> rm : content obj with dep. paths

note left /'across'/
  use File format loader representation 
  to populate vrtx, index buffers etc
end note

loop every dep asset
  rm -> rm : get current dep asset location from main asset meta table
  rm -> rm : loadAsset(depPath)
end

@enduml
```