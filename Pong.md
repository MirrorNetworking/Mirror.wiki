![Pong example](https://d2ujflorbtfzji.cloudfront.net/package-screenshot/32b47509-b23e-4e40-abed-5671e0c119da_scaled.jpg)

A simple example for "How to built a multiplayer game with Mirror" is Pong, which is included in the AssetStore package of [Mirror](https://assetstore.unity.com/packages/tools/network/mirror-129321). It illustrates the usage of [NetworkManager](NetworkManger), [NetworkManagerHUD](NetworkManagerHUD), [NetworkBehaviour](NetworkBehaviour), [NetworkIdentity](NetworkIdentity), [NetworkTransform](NetworkTransform), [NetworkStartPosition](NetworkStartPosition) and [NetworkingAttributes](NetworkingAttributes).

## Setting the number of players
First of all, let's have a look at the [NetworkManager](NetworkManger) object in the main scene. When adding the [NetworkManager](NetworkManger) component to a gameobject, a few default settings are already set (**Don't destroy on Load**, **Run in Background**, ...) For playing Pong the maximum number of players is 2, so the setting **Network Info/Max connections** will also be 2. As there are no other scenes (lobby, online or offline scene) in this sample the properties for **Offline Scene** and **Online Scene** will stay empty.

## Creating the player
Furthermore every player needs a racket to play with. Each player who joins the game will have his own controllable object, which represents him within the game. This gameobject is called _PlayerObject_. For spawning the _PlayerObject_ a prefab has to be created, containing at least a [NetworkIdentity](NetworkIdentity) component with **Local Player Authority** checked. The **Local Player Authority** allows the player to control and modify the gameobjects properties (e.g. for movement). The [NetworkManager](NetworkManger) needs a reference to this prefab, which is located in **Spawn Info/Player Prefab**. To have the player movement synchronized over the network, the player prefab also contains a [NetworkTransform](NetworkTransform).

![NetworkManagerSettings](https://i.imgur.com/myGaHm3.jpg)

## Player start position
The main scene contains 2 gameobjects with only a [NetworkStartPosition](NetworkStartPosition) component (gameobjects RacketSpawnLeft, RacketSpawnRight in the scene). These transforms will be automatically registered by the [NetworkManager](NetworkManager) as spawning positions.

![NetworkStartPositions](https://i.imgur.com/BwgPch8.jpg)

## Setting up the network 
A very convenient component for establish/testing connections is the [NetworkManagerHUD](NetworkManagerHUD). It provides basic functionality for start a game as LAN client, LAN server or host (LAN client and LAN server at the same time). It requires the [NetworkManager](NetworkManager) component.

![NetworkManagerHUD](https://i.imgur.com/1YK9WWH.jpg)

## The ball of Pong
The ball is the main focus of Pong, as this is the object needed to score points. Its [NetworkIdentity](NetworkIdentity) component has neither **Server Only** nor **Local Player Authority** checked, as it's moved by the server physics engine and can be influenced by the players. As with the _PlayerObject_ the position is synchronized via [NetworkTransform](NetworkTransform). When having multiple scenes, the ball can be spawned by the 
[NetworkManager](NetworkManger), but to keep this sample simple, it's placed directly within the main scene.

TODO: 
* insert Inspector screenshots
* scene description
* script description