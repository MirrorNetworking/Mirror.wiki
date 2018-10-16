Mirror is a fork of HLAPI.  Most of the documentation from HLAPI works for Mirror,  so we don't need to rewrite it here. Please refer to the [HLAPI Manual](https://docs.unity3d.com/Manual/UNetUsingHLAPI.html) as your primary guide.

That said, there are some important differences between Mirror and HLAPI you should be aware of:

## New features
* [Clock Synchronization](Clock-Synchronization)
* [Bandwidth](Bandwidth)
* [Increased synvar limit](Syncvar-limit)

## Incompatible changes
* [Namespace change](Namespace)
* [Transport](Transport)

## Removed features
* [Network Discovery](Discovery)
* [Lobby](Lobby)
* [NetworkServerSimple](NetworkServerSimple)
* [NetworkMigration](NetworkMigration)
* [Channels](Channel)
* [Matchmaking/Relay](Matchmaking)

## Bugs fixed
* [Wrong spawn message](https://github.com/vis2k/Mirror/commit/dbb11d863f8e2d642bc18aa02fd91a4374d060b2)
* [Reset scene objects](Reset-Scene-Object-on-reconnect)
* [Scene switch issue](https://github.com/vis2k/Mirror/commit/d1ff029cc95a69b58077a0e262c92521db77e09e)
* [Sceneid mismatch](Sceneid-mismatch)
* [Writing/reading out of range error](https://issuetracker.unity3d.com/issues/unet-networkwriter-dot-write-causing-readstring-slash-readbytes-out-of-range-errors-in-clients)

## Mirror Examples
* [Pong](Pong)

## Mirror Concepts
* [AssetId, SceneId, NetId, ConnectionId](AssetId,-SceneId,-NetId,-ConnectionId)