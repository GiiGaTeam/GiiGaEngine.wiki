![UseCase](https://github.com/user-attachments/assets/20457fd6-6011-45b7-b2db-87d8248dea50)

```
@startuml

:User: --> (Open/Create Project)
:User: --> (Import Asset)
:User: --> (Assemble Scene)
:User: --> (Save/Load Scene)

(Assemble Scene) <.. (Place Asset On Scene) : extend

(Place Asset On Scene) <.. (Drag Drop Asset To Scene Tree): extend

(Place Asset On Scene) <.. (Drag Drop Asset To ViewPort): extend

(Assemble Scene) <.. (Create New Entity) : extend

(Create New Entity) <.. (Add Components) : extend

(Add Components) <.. (Assign Asset in Comp Propts) : extend

@enduml
```