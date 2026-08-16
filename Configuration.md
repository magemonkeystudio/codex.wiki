# Configuration

Codex's main config lives at `plugins/CodexCore/config.yml`. Reload it in-game with `/codex reload`
(see [[Commands]]).

## Full default file

```yaml
core:
  lang: en
  command-aliases: codex,codexengine,codexcore

locale:
  world-names:
    world: 'World'
    world_nether: 'Nether'
    world_the_end: 'The End'

Features:
  chat-enabled: true
  scoreboards-enabled: true

Settings:
  command-cooldown-message: "&4Please wait &6{time} seconds &4before using the command again."

file-timings: false

bungee: false
bungee_id: codexcore

onJoin: []
onFirstJoin: []
onInteract: []

debug: false
removeBoatOnExit: true

unstuck:
  cooldown: 30
  warmup: 5

action-bar-legacy: false
```

---

## `core`

### `core.lang` *(inert)*
Auto-injected on first run, but **nothing reads it**. The value is parsed into a field that has no
consumers.

The key that actually selects the language file is `general.lang`, which is not in the shipped file
and must be added by hand:

```yaml
general:
  lang: en
```

Ships with `en` and `cn`. See [[Localization]].

### `core.command-aliases`
Comma-separated list of labels the main command registers under. The **first entry is the primary
label** and is what appears in help output and in permission-related messages.

```yaml
core:
  command-aliases: codex,codexengine,codexcore
```

With the default above, `/codex`, `/codexengine`, and `/codexcore` are all equivalent.

### `core.prefix`
Not present in the shipped file — Codex writes it on first run if missing, defaulting to the plugin
name. It sets the prefix shown in front of plugin messages and supports colour codes.

```yaml
core:
  prefix: '&6Codex'
```

---

## `locale.world-names`

Display names substituted for world folder names in messages. Add an entry per world; worlds without
an entry fall back to their raw folder name.

```yaml
locale:
  world-names:
    world: 'World'
    world_nether: 'Nether'
    world_the_end: 'The End'
    skyblock: '&bSkyblock'
```

---

## `Features` (deprecated modules)

> ⚠️ Both toggles control modules from the legacy **mccore** codebase, which is **deprecated**. New
> setups should leave both `false` and use dedicated plugins instead.

Both default to `true` for backwards compatibility.

| Key | Effect |
|---|---|
| `chat-enabled` | Enables the [[Chat Module]] and its `/chat` commands |
| `scoreboards-enabled` | Enables the [[Scoreboard Module]] and its `/board` commands |

```yaml
Features:
  chat-enabled: false
  scoreboards-enabled: false
```

Turn these off if another plugin already manages chat formatting or scoreboards — running both
produces conflicts, and Minecraft allows only one sidebar objective per player.

---

## `Settings`

### `Settings.command-cooldown-message`
Shown when a player runs a command still on cooldown. `{time}` is replaced with the remaining
seconds.

```yaml
Settings:
  command-cooldown-message: "&4Please wait &6{time} seconds &4before using the command again."
```

---

## Top-level keys

### `file-timings` *(deprecated)*
When `true`, logs how long each configuration file takes to load. Default `false`.

> ⚠️ This setting is read only by the legacy **mccore** config layer and applies solely to files
> loaded through it. It has no effect on configs using the current `JYML` loader, so on a modern
> setup it will report little or nothing.

### `bungee` / `bungee_id`
Enables BungeeCord messaging support and sets the channel identifier used to talk to the companion
`Codex-Bungee` plugin. Both sides must use the same `bungee_id`.

```yaml
bungee: false
bungee_id: codexcore
```

### `debug`
Enables verbose debug logging. Noisy — leave off unless you are chasing a bug or have been asked for
debug output on Discord.

### `removeBoatOnExit`
When `true`, boats are removed once the last passenger exits. Helps with boat litter on public
servers.

### `action-bar-legacy`
Forces the legacy action bar packet path. Set to `true` if action bar messages do not display
correctly on your server version. See [[Version Support]].

### `unstuck`
Controls the `/stuck` command.

```yaml
unstuck:
  cooldown: 30   # seconds between uses, per player
  warmup: 5      # seconds the player must stand still before teleporting
```

During the warmup the player must not move — moving cancels the teleport. See [[Commands]].

### `onJoin` / `onFirstJoin` / `onInteract`
Command automation. These have their own page: [[Join and Interact Commands]].

---

## Reloading

```
/codex reload
```

Requires `codexcore.admin`.

> ## ⚠️ `/codex reload` does not re-read `config.yml`
>
> On the engine, `reload()` only re-applies settings **already held in memory** — it rebuilds the
> config template from the existing in-memory document and never re-reads the file from disk.
>
> **Edit `config.yml` and restart the server.** No key in this file takes effect from `/codex reload`
> alone.
>
> (Child plugins built on Codex do a fuller reload, so `/fabled reload` and similar may behave
> differently. This limitation is specific to the engine.)

Even setting that aside, several keys are parsed once during startup and would need a restart
regardless: `onJoin`, `onFirstJoin`, `onInteract`, and both `Features` toggles all bind listeners,
tasks, and commands at enable time.
