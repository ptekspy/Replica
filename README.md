# Replica

Replica is a lightweight Roblox state replication library that manages server-owned state, lifecycle, and client subscriptions.
It supports:

- server-managed replicated state objects (`Replica`)
- individual client subscription control
- bind-to-instance lifetime handling
- remote write libraries (`WriteLib`) for safe, replicated state mutation
- client-side event forwarding through `FireServer` and `UFireServer`

## Installation

Install the package with wally:

```bash
wally add ptekspy/Replica
```

## Package layout

The package includes separate server and client entrypoints:

- `src/Server/init.luau` — server-side Replica API and replication logic
- `src/Client/init.luau` — client-side Replica API and event handling
- `src/Server/Types.luau` — server-side type definitions
- `src/Client/Types.luau` — client-side type definitions

## Usage

Example server setup:

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Replica = require(ReplicatedStorage.Packages.Replica.src.Server.init)

local token = Replica.Token("MyToken")
local replica = Replica.New({
	Token = token,
	Tags = {Group = "Players"},
	Data = {Health = 100, Inventory = {}},
})

replica:Replicate()
```

Example client usage:

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Replica = require(ReplicatedStorage.Packages.Replica.src.Client.init)

Replica.RequestData()
Replica.OnNew("MyToken", function(instance)
	print("Replica created:", instance:Identify())
	instance.OnSet("Health", function(newValue, oldValue)
		print("Health changed from", oldValue, "to", newValue)
	end)
end)
```

## Core API

### Server API

- `Replica.Token(name)` — create a unique replica token
- `Replica.New(params)` — create a new replica with `Token`, optional `Tags`, `Data`, and `WriteLib`
- `replica:Replicate()` — broadcast the replica to all ready clients
- `replica:Subscribe(player)` / `replica:Unsubscribe(player)` — selectively manage client subscriptions
- `replica:BindToInstance(instance)` — bind replica lifetime to a Roblox instance
- `replica:Set(...)`, `:SetValues(...)`, `:TableInsert(...)`, `:TableRemove(...)`, `:Write(...)` — mutate replica state on the server
- `replica:FireClient(...)`, `:FireAllClients(...)`, `:UFireClient(...)`, `:UFireAllClients(...)` — send events to subscribed clients
- `Replica.FromId(id)` — lookup an existing replica by ID

### Client API

- `Replica.RequestData()` — request initial replica state from the server
- `Replica.OnNew(token, listener)` — listen for new replicas created with a matching token
- `Replica.FromId(id)` — lookup a replica by ID on the client
- `replica:OnSet(path, listener)` — listen for value changes at a specific data path
- `replica:OnWrite(function_name, listener)` — listen for remote write invocations
- `replica:OnChange(listener)` — listen for any state change on the replica
- `replica:FireServer(...)` / `replica:UFireServer(...)` — fire replica-specific events back to the server

## Notes

- Replica paths support string and number keys.
- Bind tags are managed automatically when a replica is bound to an instance.
- The client and server both carry type definitions for the Replica API to improve Luau safety.
