```text
>>> import ProfileStore
>>> help(ProfileStore)
Help on fork ProfileStoreFixed:
```

# ProfileStoreFixed

**ProfileStore** is a Roblox DataStore wrapper for saving player data. It caches a player's data on one server, auto-saves it, and uses session locking so two servers cannot load the same profile at once, which prevents item duplication in games with trading. This repository is a fork of [MadStudioRoblox/ProfileStore](https://github.com/MadStudioRoblox/ProfileStore) by loleris (MAD STUDIO), copied at version 1.0.3, with no changes of its own <sup>[1]</sup>.

| | |
| --- | --- |
| **Original author** | loleris, MAD STUDIO |
| **Upstream** | [MadStudioRoblox/ProfileStore](https://github.com/MadStudioRoblox/ProfileStore) |
| **Written in** | Luau, one ModuleScript |
| **Runs on** | Roblox server only |
| **Version** | 1.0.3 (Wally: `lm-loleris/profilestore`) |
| **License** | Apache 2.0 |

```text
Contents
  1  Install    2  Usage    3  API    4  Limits    5  References
```

## 1  Install

- **Roblox library:** [ProfileStore model](https://create.roblox.com/store/asset/109379033046155/ProfileStore), placed in `ServerScriptService`.
- **Wally:** `ProfileStore = "lm-loleris/profilestore@1.0.3"`
- **Rojo:** copy `ProfileStore.luau` into your project.

## 2  Usage

```luau
local ProfileStore = require(game.ServerScriptService.ProfileStore)

local PlayerStore = ProfileStore.New("PlayerStore", { Cash = 0, Items = {} })

game.Players.PlayerAdded:Connect(function(player)
	local profile = PlayerStore:StartSessionAsync(`{player.UserId}`, {
		Cancel = function() return player.Parent ~= game.Players end,
	})
	if profile == nil then
		player:Kick("Data failed to load")
		return
	end
	profile:AddUserId(player.UserId)
	profile:Reconcile()
	profile.OnSessionEnd:Connect(function() player:Kick("Data session ended") end)
end)
```

Change `profile.Data`, and it is saved on the next auto-save and when `profile:EndSession()` is called. The full version of this example, with player-leave handling, is in the [tutorial](docs/tutorial/index.md).

## 3  API

| Call | Purpose |
| --- | --- |
| `ProfileStore.New(name, template)` | Create a store |
| `store:StartSessionAsync(key, params)` | Load a profile and lock it to this server |
| `store:GetAsync(key, version)` | Read a profile without a session |
| `store:MessageAsync(key, message)` | Send a message to a profile's active session |
| `store:VersionQuery(key, ...)` | List older saved versions |
| `store:RemoveAsync(key)` | Delete a profile |
| `profile:EndSession()` | Save and release the lock |
| `profile:Reconcile()` | Fill missing fields from the template |

Full reference: [docs/api.md](docs/api.md).

## 4  Limits

ProfileStore is built for per-player data. It is not meant for leaderboards, global state, or frequent writes to one key from many servers.

## 5  References

<sub>

1. **^** [MadStudioRoblox/ProfileStore](https://github.com/MadStudioRoblox/ProfileStore). Original project and issues.
2. **^** [ProfileStore documentation](https://madstudioroblox.github.io/ProfileStore/).

</sub>
