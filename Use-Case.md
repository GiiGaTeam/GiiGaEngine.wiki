![UseCase](https://github.com/user-attachments/assets/f8fc2ade-b2ce-4ef4-bd78-179daaf5a149)

```
@startuml

:User: --> (Open/Create Project)
:User: --> (Import Asset)
:User: --> (Assemble Scene)
:User: --> (Save/Load Scene)

(Assemble Scene) ..> (Place Asset On Scene) : include

(Place Asset On Scene) <.. (Drag Drop Asset To Scene Tree): extend

(Place Asset On Scene) <.. (Drag Drop Asset To ViewPort): extend

(Assemble Scene) ..> (Create New Entity) : include

(Create New Entity) <.. (Add Components) : extend

(Add Components) <.. (Assign Asset in Comp Propts) : extend

@enduml
```