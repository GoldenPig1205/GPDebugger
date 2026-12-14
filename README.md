# GPDebugger

A debugging plugin for the **EXILED framework** in SCP: Secret Laboratory.
It captures event logs, handler activity, and network activity, then prints readable output to the in-game client console.



https://github.com/user-attachments/assets/d0eafc0c-2b5f-4a38-ad05-4150d8e74eec



## Features

- **Event logging**: Automatically subscribes to `Exiled.Events.Handlers` events and prints their values.
- **Handler filtering**: Restrict logging to selected handlers with `handler_whitelist`, or hide specific handlers at runtime.
- **Event ignoring**: Ignore spammy event names from the console output.
- **Network logging**: Track network methods and network messages in real time.
- **Network ignoring**: Ignore specific network method or message names from the console output.
- **Object inspection**: Use `gpdebug print hit` to inspect the object you are looking at.
- **Component inspection**: Use `gpdebug print player/hit ComponentName` to inspect a specific component on a player or game object.
- **Feature inspection**: Use `gpdebug print <class>` or `gpdebug print player` to inspect Exiled feature classes or players.
- **Search**: Use `gpdebug search <name>` to find scene transforms by name, inspect their position/size, and teleport to a numbered result.
- **Live pointer inspection**: Use `gpdebug pointer on` to show detailed information about the Transform under your crosshair in a top-left HintServiceMeow overlay.
- **Prefab debugging**: Use `gpdebug prefab` to list, spawn, and safely remove network prefabs created by GPDebugger. `ggdebug` is also supported as an alias.
- **Server time control**: Use `gpdebug time` to pause, resume, or slow down the server simulation for debugging.

## Commands

Use these commands in the Remote Admin console.

| Command | Description |
|---|---|
| `gpdebug` or `gpdebug help` | Show detailed help. |
| `gpdebug handler start` | Enable event handler logging for you. |
| `gpdebug handler stop` | Disable event handler logging for you. |
| `gpdebug handler ignore add <HandlerName>` | Ignore a handler from event logging. |
| `gpdebug handler ignore remove <HandlerName>` | Remove a handler from the ignore list. |
| `gpdebug handler list` | Show handler whitelist, ignored handlers, active handlers, and available `Exiled.API.Features` classes. |
| `gpdebug network start` | Enable network logging for you. |
| `gpdebug network stop` | Disable network logging for you. |
| `gpdebug network ignore add <Name>` | Ignore a network method or network message. |
| `gpdebug network ignore remove <Name>` | Remove a network method or network message from the ignore list. |
| `gpdebug network list` | Show ignored and active network methods/messages. |
| `gpdebug pointer on` | Enable the live pointer Transform inspector. |
| `gpdebug pointer off` | Disable the live pointer Transform inspector. |
| `gpdebug prefab list [filter]` | List or search available `PrefabType` names. |
| `gpdebug prefab spawn <PrefabType/enumIndex>` | Spawn a tracked prefab by its name or the numeric index shown by `prefab list`. |
| `gpdebug prefab remove` | Remove the tracked prefab under your crosshair. |
| `gpdebug prefab remove <ID>` | Remove a tracked prefab by its GPDebugger ID. |
| `gpdebug prefab remove all` | Remove every prefab spawned through GPDebugger. |
| `gpdebug prefab lineup [spacing]` | Spawn every available prefab in a straight line with a `TextToy` name label. Default spacing is 5 metres. Aliases: `showcase`, `gallery`. |
| `gpdebug time pause` | Set the server simulation time scale to `0`. |
| `gpdebug time freeze` | Freeze other players, dynamic physics, pickups, and active grenade fuse timers while leaving the command user free to move. Doors remain usable. |
| `gpdebug time unfreeze` | Restore the states captured by world freeze mode. |
| `gpdebug time resume` | Restore the server simulation time scale to `1`. |
| `gpdebug time scale <0-10>` | Set a custom simulation time scale, such as `0.25`. |
| `gpdebug time status` | Display the current simulation time scale. |
| `gpdebug print <class>` | Print public static properties of an Exiled feature class. |
| `gpdebug print player [playerName]` | Print player properties for yourself or a target player. |
| `gpdebug print player [playerName] <ComponentName>` | Print component properties of a player. |
| `gpdebug print hit` | Inspect the object you are looking at and matched Exiled API features. |
| `gpdebug print hit <ComponentName>` | Inspect a specific component on the object you are looking at. |
| `gpdebug search <name>` | Search scene transforms by name and list numbered results with position, rotation, scale, and bounds size. |
| `gpdebug search <name> <number>` | Teleport yourself to the numbered search result. |
| `gpdebug search component <componentName>` | Search scene objects that have the specified Unity component. Component names and full type names are accepted. |
| `gpdebug search component <componentName> <number>` | Teleport yourself to the numbered component-search result. |

### Print Command Examples

```
gpdebug print player                           # Print your own player properties
gpdebug print player 8                         # Print player ID 8's properties
gpdebug print player CharacterController       # Inspect your CharacterController component
gpdebug print player 8 Rigidbody               # Inspect player ID 8's Rigidbody component
gpdebug print hit                              # Inspect the object you are looking at
gpdebug print hit Transform                    # Inspect the Transform component of the object you're looking at
gpdebug print Server                           # Print Server class properties
```

### Search Command Examples

```
gpdebug search Door                            # List transforms with names containing Door
gpdebug search Door 3                          # Teleport to result #3 from the Door search
gpdebug search capybara                        # Matches names like capybara, capybara (1), and BigCapybaraDoor
gpdebug search capybara 2                      # Teleport to result #2 from the capybara search
gpdebug search component Rigidbody             # List scene objects with a Rigidbody
gpdebug search component BoxCollider 3         # Teleport to component-search result #3
gpdebug search component UnityEngine.MeshCollider # Full type names also work
```

## Configuration

```yml
gp_debugger:
  is_enabled: true
  debug: false
  console_message_length_limit: 100
  console_message_color: 'white'
  pointer_inspector_update_interval: 0.25
  pointer_inspector_max_distance: 200
  pointer_inspector_x_coordinate: 0
  pointer_inspector_y_coordinate: 400
  pointer_inspector_font_size: 15
  pointer_inspector_max_lines: 40
  pointer_inspector_transform_selection_radius: 0.35
  pointer_inspector_scene_cache_lifetime: 5
  handler_whitelist: []
  ignored_handlers: []
  ignored_events:
  - 'Player.MakingNoiseEventArgs'
  - 'Player.TriggeringTeslaEventArgs'
  - 'Item.UsingRadioPickupBatteryEventArgs'
  - 'Item.UsingRadioBatteryEventArgs'
  ignored_network_methods:
  - 'TargetReplyEncrypted'
  - 'TargetSyncGameplayData'
  - 'CmdSendEncryptedQuery'
  ignored_network_messages:
  - 'SpawnMessage'
  - 'ObjectDestroyMessage'
  - 'NetworkPingMessage'
  - 'NetworkPongMessage'
  - 'FpcFromClientMessage'
  - 'SubroutineMessage'
  - 'StatMessage'
  - 'VoiceMessage'
  - 'TransmitterPositionMessage'
  - 'ElevatorSyncMsg'
  - 'FpcOverrideMessage'
  - 'TimeSnapshotMessage'
  - 'EntityStateMessage'
  - 'FpcPositionMessage'
  - 'EncryptedMessageOutside'
```

## Notes

- `handler_whitelist` is an allow-list. If it contains items, only those handlers are shown.
- `ignored_handlers` hides specific handlers from handler logging.
- `ignored_events` suppresses specific event names.
- `network` logging is controlled at runtime with `gpdebug network start/stop`.
- `ignored_network_methods` and `ignored_network_messages` hide specific network items.
- Component names are case-sensitive (e.g., `CharacterController`, `Rigidbody`, `Transform`).
- `search` uses case-insensitive partial matching, so `Door` can match `Door`, `Door (1)`, and `BreakableDoor`.
- Search result numbers start at 1. `gpdebug search <name> <number>` teleports you to the numbered result shown by the same search.
- `search component` uses case-insensitive exact matching for a component's short or full type name. It uses Unity's component lookup, so a base type such as `Collider` also finds objects with derived collider types.
- Search output is limited to the first 50 results to keep the Remote Admin console readable.

## Building for SCP:SL

GPDebugger 1.2.8 defaults to the 15.0 public beta with EXILED 10.0.0-beta1,
LabAPI 2.0 and a matching HintServiceMeow EXILED build. The project targets
.NET Framework 4.8. Use the dedicated server's Northwood.SCPSL, DigitalDust,
Northwood, Mirror and Unity libraries alongside the plugin references.
The build publicizes Northwood.SCPSL locally. Deploy only GPDebugger.dll.

Run these commands from the repository root. Override `EXILED_REFERENCES`
with the path to the matching DLLs if you use a different directory layout.

| Target | Default reference folder relative to the project file | Build |
|---|---|---|
| 15.0 | `../../../EXILED_REFERENCES_15` | `dotnet build GPDebugger/GPDebugger.csproj -c Release` |
| 14.x with EXILED 9 | `../../../EXILED_REFERENCES` | `dotnet build GPDebugger/GPDebugger.csproj -c Release -p:GameVersion=14` |

On Windows the 15.0 build copies GPDebugger.dll to `%APPDATA%\EXILED\Plugins`.
Pass `-p:ExiledPluginsDirectory=` to skip copying or specify a different destination.
The 14.x build writes to `bin/Release/14/net48` and only deploys if given an explicit destination.

## Author

- **GoldenPig1205**








