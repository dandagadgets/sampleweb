# Trims SMP: rank setup (LuckPerms)

Paste these into the **server console** one at a time. In console you leave out the leading `/`.
Ranks: `default` (new player) → `member` → `mod` → `admin`.

## Default: anyone who joins

```
lp group default permission set essentials.spawn true
lp group default permission set essentials.home true
lp group default permission set essentials.sethome true
lp group default permission set essentials.delhome true
lp group default permission set essentials.tpa true
lp group default permission set essentials.tpaccept true
lp group default permission set essentials.tpdeny true
lp group default permission set essentials.msg true
lp group default permission set essentials.reply true
lp group default permission set essentials.afk true
lp group default permission set essentials.ignore true
lp group default permission set essentials.helpop true
lp group default meta setprefix 10 "&7"
```

## Member: trusted players (3 homes, /back)

```
lp creategroup member
lp group member parent add default
lp group member permission set essentials.sethome.multiple true
lp group member permission set essentials.back true
lp group member permission set essentials.back.ondeath true
lp group member permission set essentials.chat.color true
lp group member meta setprefix 20 "&a[Member] &f"
```

## Mod

```
lp creategroup mod
lp group mod parent add member
lp group mod permission set coreprotect.inspect true
lp group mod permission set coreprotect.lookup true
lp group mod permission set coreprotect.rollback true
lp group mod permission set coreprotect.restore true
lp group mod permission set essentials.kick true
lp group mod permission set essentials.mute true
lp group mod permission set essentials.tempban true
lp group mod permission set essentials.vanish true
lp group mod permission set essentials.invsee true
lp group mod permission set essentials.tp true
lp group mod permission set essentials.tphere true
lp group mod permission set essentials.socialspy true
lp group mod permission set essentials.helpop.receive true
lp group mod permission set minecraft.command.whitelist true
lp group mod meta setprefix 80 "&9[Mod] &f"
```

## Admin: full access

```
lp creategroup admin
lp group admin parent add mod
lp group admin permission set * true
lp group admin meta setprefix 100 "&c[Admin] &f"
```

## Assigning people

```
lp user <name> parent set member
lp user <name> parent set mod
lp user <name> parent set admin
whitelist add <name>
```

Give yourself `admin`. Only use `op` when you really need vanilla commands; with `*` you usually won't.
