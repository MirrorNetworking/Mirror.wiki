Mirror is a fork of HLAPI.  Most of the documentation from HLAPI works for Mirror,  so we don't need to rewrite it here. Please refer to the [HLAPI Manual](https://docs.unity3d.com/Manual/UNetUsingHLAPI.html) as your primary guide.

That said, there are some important differences between Mirror and HLAPI you should be aware of:

## New features
* [Clock Synchronization](NetworkTime)
* [Bandwidth](Bandwidth)

## Incompatible changes
* [Namespace change](Namespace)
* [Transport](Transport)

## Removed features
* [Network Discovery](Discovery)
* [Lobby](Lobby)
* [NetworkServerSimple](NetworkServerSimple)
* [NetworkMigration](NetworkMigration)
* [Channels](Channel)

## Bugs fixed
* [Nondeterministic SceneID](https://github.com/vis2k/Mirror/commit/dbb11d863f8e2d642bc18aa02fd91a4374d060b2)
* [Reset scene objects](Reset-Scene-Object-on-reconnect)
