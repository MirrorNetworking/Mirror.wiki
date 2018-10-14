NetworkingAttributes are custom attributes that can be added to member functions of [NetworkBehaviour](NetworkBehaviour) scripts, to make them run on either clients or server.

### Client/Server attributes
* ```[Server]``` means don't allow a client to call that method (throws a warning or an error when called on a client)
* ```[ServerCallback]``` means don't allow a client to call that method (throws no warning). Use this for Unity gameloop methods like Start or Update, when they should only be called on the server
* ```[Client]``` means don't allow a server to call that method (throws a warning or an error when called on the server).
* ```[ClientCallback]``` means don't allow a server to call that method (throws no warning). Use this for Unity gameloop methods like Start or Update, when they should only be called on the client.

**Code example from [Pong](Pong) (Ball.cs)**
```C#
public class Ball : NetworkBehaviour
{
    public float Speed = 30;

    [ServerCallback] // only call this on server
    void Start()
    {
        // Initial Velocity
        GetComponent<Rigidbody2D>().velocity = Vector2.right * Speed;
    }

    [ServerCallback] // only call this on server
    void OnCollisionEnter2D(Collision2D col)
    {
        ...
    }
}
```

### Commands
Use ```[Command]``` attribute and 'Cmd' prefix for the function name like 'void CmdTest()'. Call this from a client to run this function on the server. Make sure to validate input etc. It's not possible to call this from a server. Use this as a wrapper around another function, if you want to call it from the server too.

The allowed argument types are;
* Basic type (byte, int, float, string, UInt64, etc)
* Built-in Unity math type (Vector3, Quaternion, etc),
* Arrays of basic types
* Structs containing allowable types
* [NetworkIdentity](NetworkIdentity)
* [NetworkInstanceId](NetworkInstanceId)
* [NetworkHash128](NetworkHash128)
* GameObject with a [NetworkIdentity](NetworkIdentity) component attached.

### RPCs
Use ```[ClientRpc]``` attributes and 'Rpc' prefix for functions like 'void RpcTest()'. The server uses an Rpc to run that function on clients.

### SyncVars
Are used to synchronize a variable from the server to all clients automatically. Don't assign to them from a client, it's pointless. Don't let them be null, you will get errors. You can use int, long, float, string, Vector3 etc. (all simple types) and [NetworkIdentity](NetworkIdentity) and GameObject if the GameObject has a [NetworkIdentity](NetworkIdentity) attached to it. You can use hooks.

### SyncLists
Don't modify them in Awake, use OnStartServer or Start. SyncListStructs use Structs. C# structs are value types, just like int, float, Vector3 etc. You can't do synclist.value = newvalue; You have to copy the element, assign the new value, assign the new element to the synclist. You can use hooks like this:
```C#
// for the official things
[SyncListString(hook="MyHook")] SyncListString mylist;
void MyHook(SyncListString.Operation op, int index) {
    // do things
}
     
// for custom structs
[SyncListString(hook="MyHook")] SyncListStructCustom mylist;
void MyHook(SyncListStructCustom.Operation op, int index) {
    // do things
}
```

TODO:
* add more code samples
* add NetworkSettings
* update information for sync lists
* create pages, descriptions and examples for each attribute
* add SyncEvent
* add TargetRPC