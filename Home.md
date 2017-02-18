Welcome to the Jm-Fox/RemoteExecution-Net wiki!

---

What this repo provides that the base currently doesn't:

[written] [cleaned up] [tests written/pass] [example projects updated/created]

[.] wip / scheduled
[/] not applicable
[x] done
[r] removed (lazy)

* Refactored dependencies so you can use RemoteExecution with no dependencies, so long as you provide a couple factories.
[x][x][x][/]
* Fix or replace tests which always fail on the first try [r]
* Fix deserialization vulnerability [x]
* Made a minor fix to void method calls (guid is wasted on correlation id) [x][x][x][/]
* Fine tuned control over directional (one/two way) method calls (Attributes) [x][x][x][r]
* Timeouts for two-way method invocations [x][x][r][r]
* Encrypted messages (lidgren) [x][x][x][x]
* Protobuf messages & serialization (depends on protobuf-net) [x][x][x][x]
* IPEndPoint provision- you can receive the IPEndPoint as a parameter in a method call (lidgren, server only) [x][x][x][x]
* Client channel wrapper- you can add functionality to an existing channel [x][x][x][/]
* Shared client channels (lidgren, can force client to use a single net peer) [x][x][x][x]
* Durable client channels (lidgren, will attempt to reconnect if connection is lost) [x][x][x][x]
* Service Fabric classes for seamless hosting in service fabric clusters [x][.][.][.]

Total progress: 36/39 (~92%)

---

I found RemoteExecution while researching networking options for a game hobby of mine. I am making these changes so I can use RemoteExecution for client/server/cluster communication.
With that in mind, here's a comment on the less than self-explanatory changes:

**Aggregate client channels**

I plan to exchange an encryption key, and pair this to the IPEndPoint. For this to be shared all services accross all nodes in the cluster, I need to have a single endpoint as the key. I don't use the address because I wish to allow multiple instances of the game running from a single ip.

**Durable client channels**

Service Fabric inherently provides a lot of reliability, but it isn't of much use if the Lidgren NetConnection closes when the service goes down, even if it's only down for a short time. Durable client channels allow for the client to be unaware of service blips and only close unexpectedly when the service is seriously down.
Durable client channels can be used from the game clients to connect to the server cluster, and for the server cluster to connect to itself. The load balancer will resolve any address discrepency for the client, while the naming service will resolve any address discrepency for the server.

---

**Scope creep**

I do not plan on changing any of the requirements. As soon as all the boxes are checked above, I will be done with this repo.