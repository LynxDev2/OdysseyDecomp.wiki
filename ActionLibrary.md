# Action library game engine and examples

This page documents the different components of the Action Library game-engine (AL) and gives examples on how these are used in SMO. SMO isn't the only game that uses AL. AL was originally created for SM3DL and has since been used in many games like SM3DW, SMO, etc.

## Sections

TODO

## LiveActor

Most visible objects in AL games inherit `al::LiveActor`. `LiveActor`s can't be created dynamically, but need to be created in scene init (Usually `StageScene::init` in smo). This is why everything in the stage is created when entering it.

All actors have an `init` function that is called right after creating the actor. This `init` function takes in an `al::ActorInitInfo` refernce. This info has general things about the actors placement like position, rotation and scale, but also other information like paramaters specified for the actor in a level editor, other actors linked to the actor, etc. Usually some kind of `initActor` function (`initActor, initActorWithArchiveName`, `initActorWithSuffix`,etc) is used to read the correct archive in `ObjectData` which has the model for the actor and a bunch of other files specifying what things should be created for the actor.
(Here)[https://github.com/MonsterDruide1/OdysseyDecomp/blob/1009a5da85435afd033d8dec8daa90977a611a12/src/MapObj/WorldMapEarth.cpp#L9]'s the very simple `init` function of the earth that spins on the kingdom selection screen of SMO:
```cpp
void WorldMapEarth::init(const al::ActorInitInfo& initInfo) {
    al::initMapPartsActor(this, initInfo, nullptr);
    makeActorAlive();
}
```
this simply initializes the actor with the archive in `ObjectData` with the same name as the actor and then makes the actor alive
