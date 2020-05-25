**Ripples** are managed by `Ripple.lua` located at `/Framework/Ripple.lua`. They are not a kind of class like Object and Data Classes, but they are actually **Data Classes** themselves, therefore they rely on `Type.lua` in `/Framework/Type.lua`. If you would like to find out how to create Data Classes instead, you can go [here](https://github.com/alphafantomu/Love-Universe/wiki/Creating-Data-Classes).

***

## About Rippling
In order to utilize and use ripples, you need to understand what they are, their limits, and how they work. 
* A **ripple** is a container for all data regarding connections and processors, best described as one person existing across multiple timelines they exist in.
* A **ripple object** is a Data Class that allows for connections to be formed and contained in an array within a **ripple**. 

In order to create a ripple, you want to tear open (or create) a ripple by using `Ripple:TearRipple(<RippleName>)`. Where _RippleName_ is the name of your ripple that you want to create. `Ripple.TearRipple` initially creates a **ripple object** per different ripple. Afterward, a **ripple** (container) will be created, and the **ripple object** will have its data stored into the **ripple** container. Using `Ripple:TearRipple(<RippleName>)` twice when _RippleName_ are the same, only one **ripple object** will be created and repeated reference will result in the same one **ripple object**. But the **ripple** (container) will also be created once, but cannot be obtained via `Ripple.TearRipple`.

* A **connection** is a container that contains data about a **connection object**.
* A **connection object** is a Data Class that is created via a **ripple object**, allows for a callback to be set, once the **connection** has been fired, the callback will run.

For instance, to create a connection you would do
```lua
local Connection = RippleObject:connect(function(...)
    print(...);
end);
```
Where _RippleObject_ would be created via `Ripple.TearRipple`. That's great, we can create a ripple and a connection, but how can the callback be fired? Well first, you need to understand that there are two kinds of ripples, the standard ripple explained above, and a proxy ripple.
* A **proxy ripple object** (also called a proxy ripple, or a processor) is an object that is essentially a modified version of a **ripple object**, but is also still connected to the original **ripple** (container). Utilizing **proxy ripple object** will allow for the object to register a connection that's linked to a ClassName and an Object Class. The connection created is not directly contained inside the **ripple** (container) but instead inside a processor container with a list of connections.

To create a **proxy ripple object** you have to make sure the **ripple** (container) exists, so, therefore, the example below would be ideal, by using `Ripple.TearRipple` we're making sure the ripple is actually created first, then we can create a proxy to that ripple by doing `Ripple.AttachProcessor` and returning it instead of the **ripple object**.

```lua
local RippleObject = Ripple:TearRipple('Moved');
local Processor = Ripple:AttachProcessor(self, 'Moved');
```

Why does a **proxy ripple object** exist? Well, originally there were two ways you could fire the connection, either fire the entire **ripple** (container) or fire a number of connections by themselves. However, when we are trying to register ripples for Object Classes when two Object Classes have a ripple with the same name their ripple events will be connected. This means when we use the first method which is firing an entire **ripple** (container) we are sending the same arguments to both the Object Classes, which can cause unnecessary calls when we shouldn't have called, incorrect arguments to the wrong connections and incorrect connection firing. 

Oh? Can't we just fire a connection to the corresponding object to prevent all that nonsense? Aw yes, that is a great idea! Except for the fact that the connection itself doesn't have reference to the corresponding object at all, so this wouldn't be possible. Fortunately, a third way was made so that this would be possible, **proxy ripple objects** attach a processor container to a **ripple** with a ClassName (ClassName for both a Object and Data Class). That way we specified a ClassName to a container containing all the connections for that class, neat. Then we fire the entire **ripple** for a specific processor container and boom we can fire the correct arguments for the correct connections.

### Firing a Ripple/Connections
There are three ways you can fire a ripple/connection. But first, understand there are managers for both ripples and connections, managers help easier execute functions on ripples and connections. For instance, a connection manager makes it easy to disconnect the connection, set, get, or fire the callback connected to the connection. A ripple manager allows you to retrieve, disconnect, and fire connections. `RippleManager` is a manager for a ripple, while a `ConnectionManager` manages a connection.

To create a `RippleManager`, simply do `Ripple:ManageRipple(Name)` where _Name_ is the name of the ripple you want to manage, creating a `ConnectionManager` is different however as you have to grab the actual connection object in order to manage it, for example `ConnectionManager:ManageConnection(Connection)` where _Connection_ is a reference to a **connection object**.

* You can **fire an entire ripple** by ```RippleManager:FireConnections(<...>)``` where <...> is the arguments you want to send to the callbacks.
* You can **fire multiple connections** by retrieving connections via ```RippleManager:GetConnections()``` or having reference to those connections, then using `ConnectionManager` to fire the connections you want to via `ConnectionManager:FireCallback(<...>)` where <...> is the arguments you want to pass to the callback.
* You can **fire processor connections** by ```RippleManager:FireProcessorConnections(ClassName, <...>)``` where ClassName is the class that the connections are connected to that you want to fire, and <...> is a variety of arguments to pass onto the callbacks for each connection. 
* You can **fire processor connections via object** by ```RippleManager:FireRippleProcessorConnections(<Object>, <...>)``` where _Object_ is an Object Class you're trying to fire connections of, where <...> is a variety of arguments to pass onto the callbacks for each connection.

### Handling Modes
`Ripple.lua` actually allows for two modes of handling callbacks. `Mode = 0` is the default mode where the system that I coded is used instead, and `Mode = 1` utilizes part of my system, but uses the love handlers in order to push events and fire callbacks. If you wish to change the mode immediately after requiring the `Ripple.lua` module you may do `Ripple.Mode = 0`, replacing 0 to whatever mode you want. However, there have been bugs with the love handler mode, such as crashing the entire game upon start despite using zero resources, it may have something to do with how the love handler is coded, so using `Mode = 0` is recommended.
***



