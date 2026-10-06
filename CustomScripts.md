# Custom Scripts

AFWall+ decides, app by app, who may use Wi-Fi, mobile data, LAN, VPN and so on. That covers most needs. Sometimes you want something the app list can't express:

- "Let every app reach my NAS at 192.168.1.10."
- "Never let anything talk to this one IP address."
- "Block incoming SSH on this phone."
- "Send all DNS lookups to my Pi-hole."

That's what custom scripts are for. You write plain `iptables` commands, and AFWall+ runs them each time it applies its rules.

> **Before you start:** custom script lines run as root and go straight into the kernel's firewall. A wrong line can block everything, or allow everything. Add a line or two at a time, check the result, then add more.

> **Only need a rule for one app?** Use **Direct rules** instead (the rules button next to the app in the list). They're simpler and stay with the app. Custom scripts are for rules that aren't about one app.

---

## Where to find it

Menu → **Set custom script**. There are two boxes:

| Box | When it runs |
|---|---|
| **Custom Startup Script** | Every time AFWall+ applies its rules: when you enable the firewall, press Apply, change a setting, or switch profiles. |
| **Custom Shutdown Script** | When you **disable** the firewall. |

Each profile has its own scripts. Switching profiles switches scripts too.

---

## Your first script

Say you want every app to be able to reach your home server, whatever the app list says:

```sh
# Home server: always reachable
iptables -A "$AFWALL_CHAIN" -d 192.168.1.10 -j RETURN
```

Press **OK** and you're done. If the firewall is on, AFWall+ applies the rules straight away.

Line by line:

- `# Home server...` is a comment. Any line starting with `#` is skipped.
- `iptables` means IPv4. More on choosing IPv4/IPv6 below.
- `-A "$AFWALL_CHAIN"` adds the rule to AFWall+'s main chain, which every outgoing packet goes through first.
- `-d 192.168.1.10 -j RETURN` means "traffic to this address: stop checking it", so AFWall+ lets it through.

---

## The ground rules

1. **One iptables command per line.** No `&&`, `;`, `|`, `>`, `$(...)`, no `if`, no `. /path/to/file`. Your lines aren't run by a shell. AFWall+ reads each line, checks it, and runs that one iptables command. This is deliberate: it means a script, or a backup someone sends you, can't sneak other commands in.
2. **Quotes work as you'd expect.** `--log-prefix "dropped: "` or `--comment 'my rule'` are fine, and a `;` or `&` inside quotes is just text.
3. **Comments:** lines starting with `#`, or anything after a `#` that starts a word.
4. **Blank lines** are fine.

If a line breaks these rules, AFWall+ tells you when you press **OK** (you can still save anyway), and shows a notification when it applies. A bad line is skipped; everything else still applies.

---

## IPv4, IPv6, or both?

The first word of the line decides:

| You write | Runs for | Use it when |
|---|---|---|
| `iptables ...` | IPv4 only | The rule has an IPv4 address in it (`192.168.1.10`) |
| `ip6tables ...` | IPv6 only | The rule has an IPv6 address in it (`2001:db8::1`) |
| `$IPTABLES ...` | IPv4 **and** IPv6 | The rule has no address, e.g. a port or protocol rule |
| `-A ...` (no binary at all) | IPv4 **and** IPv6 | Same as `$IPTABLES`, just shorter |

Example: block outgoing traffic to TCP port 25 (SMTP) over both IPv4 and IPv6:

```sh
$IPTABLES -A "$AFWALL_CHAIN" -p tcp --dport 25 -j REJECT
```

If **IPv6 support** is off in AFWall+'s preferences, `$IPTABLES` lines only run for IPv4. `ip6tables` lines still run, so you can manage IPv6 by hand if you want to.

> **Coming from an older version?** Scripts used to run once for IPv4 and once for IPv6, and people wrote `[ "$IPV6" = 0 ] && iptables ...` to keep a line to one family. That isn't allowed any more and isn't needed: start the line with `iptables` or `ip6tables` instead.

---

## Variables

| Variable | Means |
|---|---|
| `$AFWALL_CHAIN` (or `${AFWALL_CHAIN}`) | AFWall+'s main chain: `afwall`, or `afwall10`, `afwall11`, … for secondary users / work profiles. Use it instead of typing `afwall`, and your script works for every user. |
| `$IPTABLES` | First word only: "IPv4 and IPv6". |
| `$IP6TABLES` | First word only: same as `ip6tables`. |

You can glue `$AFWALL_CHAIN` to other text: `$AFWALL_CHAIN-wifi` becomes `afwall-wifi`. No other variables exist (`$IPV6`, `$BUSYBOX`, `$HOME`, … are rejected).

---

## Where can rules go?

| Chain | What goes through it | Notes |
|---|---|---|
| `$AFWALL_CHAIN` | All outgoing traffic, before any app rule | The usual place. Your lines go **first**, ahead of AFWall+'s own rules. |
| `$AFWALL_CHAIN-wifi` | Outgoing traffic on Wi-Fi | Your lines go first. |
| `$AFWALL_CHAIN-3g` | Outgoing traffic on mobile data | Your lines go first. |
| `$AFWALL_CHAIN-wifi-postcustom`, `$AFWALL_CHAIN-3g-postcustom` | Same, one step later | AFWall+ rebuilds these on every network change; your lines are put back on top each time. |
| `INPUT`, `FORWARD`, `OUTPUT` | Android's built-in chains | Handy for incoming traffic. |
| `-t nat ...`, `-t mangle ...`, `-t raw ...` | Other tables | For redirects, marks and so on. |
| Your own chain (`-N mychain`) | Whatever you send to it | See the recipe below. |

What `-j` does in AFWall+'s chains:

- `-j RETURN`: AFWall+ stops checking this packet and lets it go.
- `-j REJECT`: blocked, and the app is told straight away.
- `-j DROP`: blocked silently (the app waits until it times out).

---

## What AFWall+ does with your rules (so you don't have to)

**Applying again never makes duplicates.** AFWall+ empties its own chains before every apply. For rules you add to *other* chains (`INPUT`, `nat`, your own chains), it deletes the old copy before adding it again. Apply as often as you like.

**Network changes don't touch your rules.** Moving between Wi-Fi and mobile data only rebuilds a few routing chains. Your rules there are put back, and the rest stay where they are.

**Disabling cleans up.** When you turn the firewall off, AFWall+ removes the rules your startup script added to chains outside AFWall+ (like `INPUT` or `nat`), then runs your shutdown script. You no longer need to write the "undo" lines yourself.

**`-N`, `-D` and `-X` don't complain.** "Chain already exists" or "rule not found" aren't real problems, so you won't get a warning for them.

**If a line fails** (a typo in an option, a module your kernel doesn't have), you get a notification naming the line. Everything else is still applied.

---

## The shutdown script

Most people don't need one now that cleanup is automatic. It's for things you want *while AFWall+ is off*.

Example: keep one address blocked even when the firewall is disabled:

```sh
# Shutdown script
iptables -A OUTPUT -d 203.0.113.50 -j REJECT
```

Rules your shutdown script adds stay in place until something removes them. To remove this one when you turn the firewall back on, put the matching delete in your **startup** script:

```sh
# Startup script: remove the block the shutdown script added
iptables -D OUTPUT -d 203.0.113.50 -j REJECT
```

(`-D` never warns if the rule isn't there, so this is safe the very first time too.)

---

## Recipes

### Let every app reach your local network

```sh
iptables -A "$AFWALL_CHAIN" -d 192.168.1.0/24 -j RETURN
```

### Block one address for every app

```sh
iptables  -A "$AFWALL_CHAIN" -d 203.0.113.50 -j REJECT
ip6tables -A "$AFWALL_CHAIN" -d 2001:db8::50 -j REJECT
```

### Block a port everywhere, IPv4 and IPv6

```sh
$IPTABLES -A "$AFWALL_CHAIN" -p tcp --dport 25 -j REJECT
```

### Block incoming connections to a port (e.g. SSH)

```sh
$IPTABLES -A INPUT -p tcp --dport 22 -j DROP
```

### Send all DNS to your own server (IPv4)

```sh
iptables -t nat -A OUTPUT -p udp --dport 53 -j DNAT --to-destination 192.168.1.2:53
iptables -t nat -A OUTPUT -p tcp --dport 53 -j DNAT --to-destination 192.168.1.2:53
```

Your DNS server must also be allowed: either let the apps through in the app list, or add a `RETURN` rule for `192.168.1.2` as in the first recipe.

### Group rules in your own chain

Handy once you have more than a few rules:

```sh
$IPTABLES -N my-rules
$IPTABLES -F my-rules
iptables  -A my-rules -d 192.168.1.10 -j RETURN
$IPTABLES -A my-rules -p tcp --dport 25 -j REJECT
$IPTABLES -A "$AFWALL_CHAIN" -j my-rules
```

`-N` creates the chain (no warning if it already exists). `-F` empties it, so when you change or remove a line inside `my-rules`, the old version doesn't stay behind. The line with an IPv4 address starts with `iptables`; the others work for both families.

---

## Changing or removing lines: one gotcha

Cleanup works from the script **as it is now**. Say your script added a rule to `INPUT` and you delete that line from the script. AFWall+ no longer knows about that rule, so it stays until the next reboot. Two easy ways around this:

- **Turn the firewall off first**, edit the script, then turn it on again. The old rules are removed while AFWall+ still knows about them.
- Or keep your rules in **your own chain with a `-F` line** (see the recipe above). Then removed lines disappear on the next apply.

Rules in AFWall+'s own chains (`$AFWALL_CHAIN`, `-wifi`, `-3g`, …) are never a problem: those chains are emptied on every apply.

---

## Checking that it worked

- **Menu → Show rules** shows the firewall rules currently in place.
- From a computer: `adb shell su -c 'iptables -S'` (and `ip6tables -S`). Add `-t nat` for nat rules.
- Watch for the **"Custom script errors"** notification. It names the line and the reason.

### Common messages

| Message | What to do |
|---|---|
| *shell syntax is not supported (found &&)* | Split it into separate lines. For "only IPv4 / only IPv6", start the line with `iptables` / `ip6tables`. |
| *only iptables commands are allowed, not echo* | Only `iptables`, `ip6tables`, `$IPTABLES`, `$IP6TABLES` or an option like `-A` can start a line. |
| *$IPV6 can't be used here* | See "IPv4, IPv6, or both?" above. |
| *it needs exactly one iptables command such as -A, -I, …* | Every line must do exactly one thing: add (`-A`/`-I`), delete (`-D`), create a chain (`-N`), flush (`-F`), set a policy (`-P`), and so on. |
| *listing commands (-L) do nothing in a script* | Use **Show rules** or `adb` to look at rules. |
| *a quote is not closed* | Check your `"` and `'`. |
| A line **failed** (not ignored) | iptables itself refused it. Common causes: an IPv4 address in an IPv6 rule (use `iptables` instead of `$IPTABLES`), a typo in an option, or a match your kernel lacks. Try the same command in `adb shell su` to see the full error. |

---

## Migrating an old script

Most old scripts keep working as they are. Check for these:

| Old | New |
|---|---|
| `$IPTABLES -A "afwall" ...` | Still works. `"$AFWALL_CHAIN"` is better (works for every user). |
| `[ "$IPV6" = 0 ] && iptables ...` | `iptables ...` (IPv4 only) |
| `[ "$IPV6" = 1 ] && ip6tables ...` | `ip6tables ...` (IPv6 only) |
| `. /data/local/afwall.sh` (sourcing a file) | Not supported. Paste the commands into the script box instead. |
| `iptables -D INPUT ... ; iptables -A INPUT ...` | Just `iptables -A INPUT ...`. AFWall+ removes the old copy itself. |
| Undo lines in the shutdown script | Usually no longer needed: rules outside AFWall+'s chains are removed on disable. |
| `$BUSYBOX ...` | Not supported; only iptables commands can run. |

---

## If you lock yourself out

A bad rule blocks everything? Turn the firewall **off** in AFWall+. That empties AFWall+'s chains and removes your startup rules from the other chains. Then open **Set custom script**, fix or clear the script, and turn the firewall on again.

If a rule *you added in the shutdown script* is the problem, rebooting clears it (Android starts with fresh firewall rules). Then fix the shutdown script.
