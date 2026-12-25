# Deploy Kit — operator manual

For the integrator in front of the rack. No spec reading required.

Code font is used for two different things in this manual, and it is worth knowing which
is which:

- **Messages** — quoted on their own line or in a table's first column. These are strings
  the plugin actually writes, to the **Activity Log**, the **Deploy banner** or the
  **Status** bar. If you see one on screen, this is the page that explains it. Anything
  shown as `<like this>` inside a message is filled in at the time — a name, an address, a
  number of seconds.
- **Names** — controls (`Refresh`, `Assign`), pairing states (`VERIFYING`) and outcome
  words (`FAILED`, `COMPROMISED`). These label things you see; they are not necessarily
  printed verbatim anywhere. §7 says exactly how the outcome words reach the log.

---

## 1. What Deploy Kit is

Deploy Kit finds Q-SYS peripherals on the network and **pairs** them to the inventory
items in your design — by renaming the device to the inventory name, and optionally
setting its LAN A address at the same time. It replaces walking to each device with a
laptop.

It listens for the devices' own multicast announcements (QDP). It does not ask the Core
for a device list, except for the optional cross-check (§18), so a device only appears once it
has announced itself.

Three pages:

| Page | What it does |
|---|---|
| **Devices** | Read-only list of every device heard on the network that announces a MAC (the rest are named on the Utilities diagnostics card, §17). Sort, filter, page through, flash a device's ID light. |
| **Deploy** | Pairing. This is where the work happens. |
| **Utilities** | Device actions — Reboot, Set DHCP, Set Static, and **Export Devices** (§14). Device Password (§19); Set Password, Remove Password and Set Password on Listed (§20). Plus diagnostics: the Core's interfaces, the discovery health card (including devices it hears but cannot list, §17, and the Core cross-check, §18), the idle-timeout setting. Download Log remains unavailable (§13). |

`Refresh` and the `Status` bar are in the header and apply to every page. Pressing
`Refresh` re-reads the design inventory, clears stale warnings and forces a fresh read of
every device's design/firmware; it logs `Refresh: re-reading inventory and re-enriching`.

---

## 2. Before you start

**Discovery must be listening.** Check the header LED and the **diagnostics card** on
Utilities. If discovery is down, pairing is refused — there is no way to confirm a rename
without hearing the device announce its new name.

**The design must have inventory items to pair to.** Deploy Kit reads them from the
running design. The name markers and first-install rules are in §6.

**Devices must be recent.** A device that has not announced itself for **60 seconds** is
treated as gone for the purpose of writing to it. Devices go gray on the Devices page
after 10 seconds of silence and drop off the list at 60.

**Do not swap or unplug a device while an action is running on it, or within a few seconds of pressing
its ID button.** If another device takes over its address at that moment, the other device can receive
the settings or the login session. Deploy Kit refuses the write when it sees the change in time (§8).

---

## 3. Pairing a device

The **Directions** panel on the Deploy page walks the four steps and ticks them off as
you go (`[x]` done, `[ ]` pending):

```
[ ] 1. Pick Location / Model / Name (queue: free, Missing)
[ ] 2. Pick a device or Pair with ID for Next Up at arming
[ ] 3. Press Assign, or the ID button (renames, sets DHCP)
[ ] 4. Confirm the design adopts it
```

There are three ways to do step 2.

### Mode A — Pick from list

Choose the inventory **Location / Model / Name**, then choose the device from the
**Device** dropdown. Press **Assign**.

### Mode B — Pair with ID

> **Pressing the ID button on the device commits the pairing.** The plugin renames the device
> and sets its LAN A to DHCP at once. You do not press **Assign**.

Switch **Pair with ID** on. The plugin builds the queue from the **Location** and **Model** filters.
**If the queue is not empty, its next name is used, not the Name you selected.** The queue can hold
Missing names (`○`, §6) as well as free ones. The selected **Name** is used only when the queue is empty.
To give one exact name to one device, use **Pick from list** (Mode A).

**The name is fixed at arming.** The Activity Log line names it:
`armed: press the ID button on the device for <name>`. Selecting another name under **To Be Paired**
to skip ahead changes a later arm, not the current press. If you are not sure which name is armed,
press **Cancel**. That stops the walk.

At arming the plugin also requests OFF for matching devices it knows are lit.

**Wait about a second after arming before you press the ID button.** The plugin must see the light off
first, and only then does the light coming on count as a press. A device whose light is already on
cannot select itself. Some devices leave ID state out of their discovery packets. The plugin reads
those over HTTP every few seconds, and more slowly when there are many of them, so wait longer.

If you just turned on an ID light on the Devices page, **Pair with ID** does not arm yet. It logs
`cannot arm by ID: an ID light request may still take effect; wait 10 seconds, then arm again`. Without
that wait, the light could come on during the arm and pair a device nobody pressed. If you arm right after
that wait, allow about three seconds before you press.

If an early press did nothing, press the button until the light goes off. Wait, then press it once more.

Press the physical ID button on the device you want. First press wins; a second press
while the write is in flight is ignored.

While Pair with ID is running, a Devices page **ID** toggle can turn a light off but not on (§11).

If nothing is selected and the queue is empty, arming is refused with
`select an inventory Name, or build a queue, before arming Pair-by-ID` — the plugin will
not arm against a target it does not have.

> **⚠ Pair by ID always uses DHCP.** When you arm by ID you have not chosen a device yet,
> so the plugin cannot know whose subnet a static address would belong to — and one
> address cannot serve a whole room of devices anyway. Pair-by-ID renames only, and sets
> LAN A to DHCP (see §5). **If you need to set a static address, use Pick from list**,
> where you select the device first.

### Mode C — The one-shot queue (walk the room)

Set a **Location** and/or **Model** filter and switch **Pair with ID** on. The plugin
builds a queue of every free or never-deployed Missing name matching that filter and arms against the
first one. **Next Up** shows the first name in the queue.

Each time a pairing settles **successfully**, that name moves to the done list and the
plugin re-arms itself automatically for the next one — so you can walk the room pressing
ID buttons without going back to the screen. Each automatic arm works like the first (Mode B): it
fixes the next name, writes a new `armed:` line, and needs the same wait before the next press.
When the last name is done it logs
`queue complete` and switches Pair with ID off.

**A non-success pauses the walk — it does not skip.** `FAILED`, `COMPROMISED` and
`CANCELLED` all stop the auto-re-arm, deliberately: half-done devices do not get walked
past silently (§7). A rename the design has not taken yet does not stop it: the device is
renamed and confirmed, and the plugin keeps watching it.

---

## 4. ⚠ Static IP is LAN-A-only

The Static IP toggle only offers itself for a device whose **LAN A** address the plugin
knows. If the device was heard on LAN B or an AUX port, the toggle disables itself and
says so:

```
static IP requires LAN A - this device was heard on <interface>
```

**That is a documented boundary, not a bug.** DHCP pairing — rename only — still works for
that device. If you need a static address on it, set it from the device's own web UI.

The interface name in that message is the one the device was actually heard on; if the
plugin cannot name it, it says `another interface`.

Three other reasons the toggle can be disabled, all about the plugin or the Core rather
than the device. They are checked **in this order**, so the first one that applies is the
one you see:

| Message | Meaning |
|---|---|
| `pairing is unavailable - see the Status bar` | A required API is missing on this Core. The Status bar names which. |
| `static IP needs the Ping API (the candidate-IP guard) - unavailable` | This Core's firmware does not expose `Ping`, so the plugin cannot check the candidate address is free — and it will not write one blind. **You see this one even with no device selected**, deliberately: it is not fixed by picking a device. |
| `select a device first` | No device chosen yet. |

### The Gateway field — blank means "no gateway", and the write CLEARS the device's route

A subnet with no gateway is normal (QSC recommends one gateway per Core, on the NIC that
actually needs layer-3 routing), so a static write does **not** require one.

- **Blank and `0.0.0.0` mean exactly the same thing: no gateway.** Either way the plugin
  sends the literal `0.0.0.0`, and that **clears** whatever default route the device was
  holding. It does not leave the old one in place.
- Leaving Gateway blank is **not** a refusal. It builds a plan and writes it.
- When you do supply a gateway it is passed through untouched, and it still has to be on
  the same subnet as the address you are assigning — see §8.

> **⚠ The Gateway and Netmask boxes are SEEDED from this Core's own NIC — they are not read
> back from the device.** When you pick a device, the plugin looks for the Core interface on
> that device's subnet and copies its netmask and gateway into the two boxes (only while they
> are still empty). So the value you see is **what this Core uses**, which can differ from
> what the device is actually holding. Measured on the bench: the field showed `0.0.0.0`
> while the device was holding `192.168.88.1`. **Read the device's own web UI if you need to
> know its current route** — and remember that pressing Assign with the box blank or
> `0.0.0.0` will take that route away.

**In the log**, a gateway-less write announces itself:

```
static plan: no gateway - default_route will be cleared (0.0.0.0)
```

⚠ **That line prints TWICE for one press of Assign, and that is correct.** The plan is built
twice on purpose — once to validate your form before anything irreversible happens, once to
assemble the request. Two lines do not mean two writes went out.

**Scope of what was actually verified:** this behavior was probed on a **peripheral, LAN A
only** (a QIO-ML4i). A **Core**, and a device with **LAN B** in play, are unprobed.

---

## 5. ⚠ A DHCP pairing SETS LAN A to DHCP

**This is the behavior most likely to surprise you, and nothing on screen says it.**

The pairing message the plugin sends always carries an interface block. So a device whose
LAN A was **statically configured** will **move to DHCP** when you pair it with the Static
IP toggle **off**.

This is intentional — it is what the predecessor tool did, and it is what you want on a
normal deployment where devices come out of the box and get addressed by the site's DHCP
server. But it is a real change to the device that you did not explicitly ask for, so:

> **If a device already has a static address you want to keep, do not pair it with the
> Static IP toggle off.** Either pair it with Static IP on and re-enter the same address,
> or rename it from its own web UI.

This applies to **Pair by ID** too — see §3, Mode B.

> **⚠ Going back to DHCP does NOT clear the device's stored gateway.** Bench-measured: a
> device sitting static with a gateway of `192.168.88.1`, re-paired with Static IP **off**,
> came back in DHCP mode still holding `192.168.88.1`. So if you cleared a route with a
> gateway-less static write and then re-paired to DHCP, **do not be surprised when the old
> gateway reappears** — the DHCP body preserves it rather than clearing it. That is expected,
> not a fault. Only a static write carrying the literal `0.0.0.0` clears a route (§4).

---

## 6. What "verified" means

**The plugin never trusts the device's HTTP reply.** A `200` from the device means the
request was accepted, not that it was applied.

A pairing is confirmed only when the device **re-announces itself on the network** under
its new name — and its new IP, if you set one, matched back by MAC address. That can take
up to **50 seconds**. The Deploy page sits in `VERIFYING` while it waits.

After the device re-announces, the plugin then waits up to **50 seconds** more for the
**design to adopt** it — for the inventory item in Q-SYS to actually claim the device.
Adoption inside that window logs `paired: <inventory name>`. A confirmed rename still
waiting at the bound becomes `PENDING_ADOPT` (§7).

So there are three distinct milestones, and the difference between them is exactly what
§7 is about:

1. **Sent** — the device answered the write.
2. **Verified** — the device announced its new identity. The rename really happened.
3. **Adopted** — the design is now using it. Done.

### ⚠ The queue and the ✓ lag the adoption — expected, not a fault

While a pairing is in flight the Deploy page's pickers are deliberately frozen, so **the
`✓` marker and the "To Be Paired" queue do not refresh inside that window.** They refresh
when the pairing settles.

What you see, and it is measured rather than estimated: through the whole adoption window
the name you are pairing stays in **To Be Paired** with **no ✓**, and both correct
themselves at the settle repaint — on the bench, roughly four seconds after the design
finished adopting, with the window itself lasting about **11–14 seconds**.

**The live signal for that window is the Assign button, not the queue.** Its legend runs
`Writing...` → `Verifying...` → `Adopting...`, and it updates immediately at each step. Watch
that.

> **This is display lag only. Nothing behind it is stale.** The plugin re-checks adoption
> live every time it matters, so a name that still *looks* available during the window is
> refused if you try to pair it. You cannot double-pair by acting on the stale display.

### Waiting for adoption

After the adoption window, the Deploy page shows `Waiting for adoption: <name>`.
The Activity Log carries the full message:

```
<name>: renamed and confirmed. Waiting for the Core to take it over; a firmware update can take over 10 minutes
```

The queue continues to the next item. Its summary counts waiting items separately from paired items.
The plugin watches the item for 20 minutes after settlement, without blocking other device actions.
If adoption still has not completed, Status becomes Compromised with:

```
<name>: renamed and confirmed, but the design never adopted it
```

Check the item's status in Designer. The watch continues after this warning and clears its own warning if the item later adopts.
An unreadable inventory raises a fault and suspends adoption decisions until a good read.
Restarting the plugin clears the watch and its display.

The session lock does not expire from inactivity while an item is inside this watch window.
Manual Release remains available and logs the risk of another Deploy Kit pairing that item.
After a beacon failure and recovery, press Claim to regain the lock when available.

### Updating firmware

During a watched firmware update, the box reads `Updating firmware - <name>` and the **Updating Firmware** indicator lights.
It remains lit through the reported update completion and reboot phases, then clears when those phases end.
The indicator stays dark during the initial adoption window.
An update phase between inventory reads, or different firmware wording, can leave it dark.

An amplifier waiting for Mute All to be disabled leaves the watch with:

```
<name> adopted - turn off Mute All to finish
```

Check the amplifier and system before you disable Mute All.
The plugin does not operate Mute All.

### Name markers and never-deployed items

| Marker in Name | Meaning |
|---|---|
| `✓` | The design owns this name. It does not necessarily mean the device is online. |
| `…` | The item is on the adoption watch. |
| `○` | Missing, with no evidence of deployment during this plugin session. |
| none | Not Present and available for pairing. |

A Missing item becomes pairable without **Replace Owned Name** after 30 seconds of listening from the first received announcement.
The grace restarts when discovery reconnects or resumes.
The item must have no name announcement, write, reboot or adoption-watch entry during this session.
If the heard-name store fills, this exception stops applying.

CAUTION: Before you pair a `○` item, make sure that no disconnected device has that name.
A device unplugged before the plugin started can receive this marker.
The Activity Log warns:

```
<item> is marked Missing. If its device is only unplugged, this creates a duplicate.
```

A waiting item is excluded from the queue.
Re-pairing it needs Replace Owned Name when no other device holds the name.
A live holder of a waiting name still prevents replacement.

---

## 7. `FAILED`, `COMPROMISED` and `PENDING_ADOPT` — what to do next

Each outcome tells you what to do next.

**How outcomes appear in the Activity Log:**

| Outcome | The line you see |
|---|---|
| success | `paired: <inventory name>` — the word `SUCCESS` never appears on screen |
| failed | `FAILED: <reason>` |
| compromised | `COMPROMISED: <reason>` |
| cancelled | `cancelled: <reason>` — lower case, unlike the other two |
| pending adoption | The full waiting message in §6; the word `PENDING_ADOPT` is not printed. |

Everywhere below, the reason quoted in a table is the `<reason>` half of one of those
lines.

### `PENDING_ADOPT` — renamed and confirmed, waiting for the design

The rename is verified. Wait for the adoption watch (§6) instead of assigning the name again.
This outcome raises no action warning and allows the queue to continue.

### `FAILED` — nothing was applied

The write was refused before it left the Core, or the device answered and rejected it.
The device is unchanged.

**What to do:** fix the stated cause and press **Assign** again. That is safe.

### `COMPROMISED` — it may have been applied

The plugin cannot tell. Either the response was lost, or the write landed and the
confirmation did not arrive in time, or the rename verified but the adoption check could
not finish.

**What to do:** **open the Devices page and read what the device now calls itself, before
you re-issue anything.** A blind retry can rename a device twice.

**The plugin deliberately never retries a write for you**, under either outcome, for
exactly this reason.

The `COMPROMISED` reasons you will actually see:

| Message | What it means |
|---|---|
| `write may have landed - no response before timeout` | The device never answered. It may or may not have applied the change. |
| `config sent but unconfirmed` | The device answered, but never announced the change on the network inside the window. |
| `adoption check could not run - the design inventory is unreadable` | Same as above, except the plugin could not even look. The rename is verified; the adoption state is unknown. |
| `adoption check could not start` / `adoption check interrupted` | The device is renamed and verified; the adoption check did not complete. Read the Devices page. |

---

## 8. Why a write can be refused

These checks refuse the changing request. Authentication or settings reads may already have run on a JSON device.
Correct the stated cause before retrying. A prior holder rename is reported separately (§19).

| Message | Cause | What to do |
|---|---|---|
| `another device now answers at its address; wait for the Devices page to update, then try again` | Another device announced from this device's IP address, so the write could reach the wrong one. Nothing was sent. | Wait until the Devices page shows both devices correctly, then repeat the action. |
| `device stale - not seen for <N>s` | The device has not announced itself for over 60 seconds. It is off, unplugged, on another VLAN, or the multicast path is broken. | Get it announcing again — check the Devices page for it going gray. |
| `device gone` | The device is no longer in the plugin's registry at all. | Refresh; re-select. |
| `discovery paused - resume discovery to write` | **Pause Discovery** is on. Without discovery there is no way to verify a rename, so the write is refused rather than sent blind. | Switch Pause Discovery off. |
| `discovery not listening - verification impossible` | The discovery socket is down — a pinned interface that no longer exists, a failed multicast join, a missing API. Not the same as "paused": this one is accidental. | Read the diagnostics card on Utilities. |
| `IP in use - <address> answered a ping` | The static address you chose **answered a ping**, so something already has it. | Pick a different address. Note that a device can answer ICMP and announce nothing on QDP, so "it isn't in the device list" does not mean the address is free — this guard is why. |
| `candidate IP not reachable from this Core` | The address is not on any subnet this Core has an interface on. Writing it would strand the device. | Pick an address on the Core's subnet, or see §9. |
| `candidate IP is not a valid IPv4 address` | Malformed address. | Re-enter it. |
| `netmask is not a valid netmask` | Malformed mask. | Re-enter it. |
| `gateway <address> is not on the candidate's subnet (…)` | The gateway does not belong to the subnet the new address would sit in. | Correct the gateway or the mask. |
| `cannot read this Core's network interfaces - retry (route check unavailable)` | Transient — the Core's interface list could not be read, so the route check could not run. It is refused rather than guessed. | Press Assign again. |
| `Ping unavailable - cannot verify the candidate IP is free` | This firmware does not expose `Ping`. Static-IP pairing needs it. | Use DHCP pairing, or set the address from the device's web UI. |
| `cannot ping candidate <address>` | The probe itself could not run. Same fail-closed reasoning. | Retry; if it persists, use DHCP pairing. |
| `its address changed to <address>; press Assign again` | The device moved to another address while the plugin was checking the new static address. | Press Assign again. |
| `another device now holds this inventory name; check the Devices page, then retry` | Another device announced the name after you pressed Assign. The plugin does not start a rename at that point. | Read both devices on the Devices page, then press Assign again. |
| `another device answered at its address (<MAC>)` | The settings reply came from a different device. The address was probably reused. | Wait for both devices to announce again, then retry. |
| `static IP configuration is incomplete` | The plugin could not build a plan from the form. In practice: **an octet dropdown still sitting on `--Select--`**, or a **malformed** netmask or gateway typed into its box. ⚠ **Blank is not "incomplete" for either box** — a blank Netmask falls back to `255.255.255.0`, and a blank Gateway means *no gateway* and is written as such (§4). Only a *bad* value refuses. | Pick both octets. Correct or simply clear anything you typed into Netmask / Gateway. |
| `a pairing is already in progress` | One at a time. | Wait, or press Cancel. |

### And three that happen *after* the request left the Core

These are not refusals — the write was dispatched, so the device may have seen it. That is
why the first one is `COMPROMISED` and the other two are not.

| Message | Cause | What to do |
|---|---|---|
| `unreachable` / `unreachable (…)` | The Core got **no response at all** from the device. It is impossible to tell whether the device applied the change or never received it, so this settles **`COMPROMISED`**, not `FAILED` (§7). | **Read the Devices page before re-issuing.** |
| `device rejected the request (HTTP 400)` / `(HTTP 404)` | The device answered and refused. Because it answered, it demonstrably did **not** apply anything — so this is `FAILED`. | Check the device's firmware; retry is safe. |
| `device refused authorization (HTTP 401)` / `(HTTP 403)` | The device demanded credentials. Again it answered, so nothing was applied — `FAILED`. | Check the device's web UI security settings. |

### And one that is neither

| Message | Cause | What to do |
|---|---|---|
| `cancelled: cancelled before dispatch` | You pressed Cancel while the operation was still sitting in the queue, or while the plugin was pinging the new static address. The write was not sent, and nothing on the device changed. | Re-issue when you are ready. |

### If you see one of these, it is the plugin or the Core — not the device

These four mean the write never got near the device. They are not operator errors, and
retrying rarely helps on its own — read the **Status** bar, which will be carrying a
matching fault.

- `Timer API unavailable - operations cannot be bounded`
- `could not arm holder deadline`
- `HTTP dispatch failed: <error>`
- `refused before dispatch: config-mutating <action> -- <reason>`

The last one is the plugin **catching its own defect** and refusing to send a write it
would not be able to verify. Nothing was applied. Report it (§21) rather than working around it.

### Name collisions

If another discovered device already carries the inventory name you are assigning, the
plugin first checks that the inventory name is free to use. When it is, it renames the holder out of the way first — to
`<model>-<last 4 of its MAC>` — verifies **that** rename, and only then sends your
assignment. It logs `resolving name collision: <old> -> <new>`.

If the holder **cannot be moved at all**, the pairing fails with a message that names it —
`name collision unresolved - <holder> was NOT renamed: <why>…` — and **nothing is renamed**.
Your device is untouched and the holder is untouched. Safe to retry once you have dealt
with the stated cause.

A JSON holder is read before it is renamed. If its own settings no longer show the name, the reason is
`its own settings do not show this name; wait for it to announce again, then retry`.

> **⚠ But if the holder's rename was itself left in doubt, the message changes shape to
> `name collision unresolved - <old name> may now be <new name> (<reason>)` — and that one
> can settle `COMPROMISED`.** It means the plugin may have already renamed *the other
> device* while clearing the way, and could not confirm it. Your assignment was never sent,
> but a second device may now be carrying a different name. Read both names on the Devices
> page before you do anything else (§7).

The conservative inventory guard also limits which collisions can be resolved automatically.
On the measured TSC-70-G3 and TSC-101-G3 slots, a different-model holder produced Code 4
(type mismatch), so the plugin refused with zero requests. Automatic holder rename was
observed toward a QIO slot. These observations do not establish the behavior of every TSC
or firmware version. Choose another free name when the inventory guard refuses. One saved
TSC-101-G3 cleanup returned its slot to Code 3; that is not a universal recovery procedure.

Four more cases stop it cold:

- `inventory name is not free in this design` — the inventory state reserves the name.
  This includes a type-mismatch state; it does not prove the holder was adopted. Choose another name.
- `more than one discovered device holds this inventory name - resolve manually from the Devices page`
  — more than one holder; the plugin will not guess.
- `<name> needs a <model A>, not a <model B>` — the inventory slot is for a different model
  of device. **Q-SYS only ever adopts a device into a slot of its own model**, so this
  pairing could never have completed: it would have renamed the device to a name nothing
  would claim. Pick an inventory name whose model matches, or set the **Model** filter so
  only matching names are offered. Nothing was written to the device.

  On the **Pair by ID** page the same mismatch is handled differently, deliberately: the
  press is **ignored** and the walk stays armed, so one wrong button in a rack does not
  stop the queue. The Activity log records `ignored ID press on <MAC>` once per device.
- `that inventory name is already owned by this design` — the design owns this name, but no
  discovered device is currently using it. Usually that means the device that holds it is
  **powered off or unplugged**. Bring it back online and it will reappear, or choose a
  different name.

  **Replacing failed hardware hits this — that is what `Replace` is for.** If the old device
  is gone for good, turn on **Replace: pair to a name the design owns (device gone)** on the
  Deploy page and press Assign again. It releases this one refusal, clears itself as soon as
  the pairing settles, and records the use in the Activity log.

  ⚠ **`Replace` does NOT force a model mismatch or a live name conflict.** Those two
  refusals still stand, deliberately — a wrong-model pairing can never be adopted, and a name
  another *online* device is currently using is a different problem. Only turn `Replace` on
  when you know the device that owned the name is not coming back.

---

## 9. ⚠ The Advanced override strands devices

**Advanced Override** exists for routed deployments where the target subnet genuinely is
not reachable from this Core. It switches off the route guard from §8.

When you use it, the plugin logs, in full:

```
ADVANCED OVERRIDE: writing an unreachable IP; verification SKIPPED; recovery must be LOCAL (physical access to the device)
```

Read that literally:

- It writes an address **this Core cannot reach afterwards.**
- It therefore **skips verification entirely** — the device can never announce back to
  you, so there is nothing to wait for. A `paired:` line here means only *"the device answered
  the request"*, not *"the change is confirmed"*.
- **If the address is wrong, recovery is physical.** Somebody has to go to the device.

Leave it off unless you are deliberately deploying across a router and you are certain of
the address.

---

## 10. Pairing needs discovery live

**Pause Discovery is locked out once a pairing is actually running.** From the moment the
write goes out — `WRITING`, `VERIFYING`, `ADOPTING` — the toggle **greys out** and stops
accepting clicks. Pausing would close the very listener the pairing is waiting on, so the
pairing would time out into a false `FAILED` even though the write landed.

There is a **second** layer behind the greying, and you may see it if something other than
the plugin's own panel drives that control — a UCI button, or a schematic pin wired to it.
In that case the press is *refused*, the toggle **snaps straight back off**, and the plugin
writes a warning to its debug log naming the state it refused in:

```
Pause Discovery refused: a pairing is in VERIFYING
```

While a pairing is only **armed** — nothing sent yet — pausing is still allowed, by both
layers.

And while discovery is already paused, arming is refused with:

```
discovery is paused - resume discovery to pair
```

and if the socket is down rather than paused:

```
discovery not listening - check the diagnostics card
```

Obvious in hindsight, opaque in the moment: verification *is* discovery. Without the
device's announcements the plugin has no way to know a rename took.

### Pause Discovery also stops background enrichment

While paused, the plugin stops its once-a-minute background reads of each device's design
and firmware, so the **design column on the Devices page goes stale**. Anything you ask for
explicitly still runs — `Refresh`, and turning ID lights back off. Resume discovery and the
column catches up.

**Reading the design column:** `= <design>` means the device is running the same design as
this Core; `! <design>` means a different one; a bare name means the plugin knows what the
device is running but could not read this Core's design name; blank means it has not been
read yet.

---

## 11. The ID button is cosmetic

The **ID** toggle on each Devices row flashes the device's identification light. It is a
convenience, not part of pairing.

On success the activity log shows `ID on confirmed: <mac>` (or `ID off confirmed: <mac>`). If the
device does not confirm the change, you get `ID toggle not confirmed: <mac>` and the toggle
snaps back on the next repaint to its last independently observed state. An indeterminate
toggle means ID state is unknown; a successful status read updates it. From that display,
the first click requests ON. Once ON is confirmed, click again to request OFF. A missing
discovery ID field is not OFF. Such devices use status XML reads; the setter's response never
confirms a change.

Background ID reads use a 5-second minimum interval for the current Devices list and
60 seconds for other rows. Pair with ID uses 2 seconds while armed. With many devices,
updates can take longer. Filtering, sorting, paging, and devices appearing or disappearing
can change which rows get the faster idle refresh when the list repaints.

**A failed ID toggle never faults the plugin and never changes the Status bar.** It can cost you one
press in **Pair with ID**. When a request to turn a light on ends unconfirmed, the light may still
come on late, so the plugin does not count the next time that light comes on. If that happens during
an arm, the Activity Log says
`ID light on <mac> not counted: it may come from an earlier light request`. Press the ID button until
the light goes off, then once more. A request that takes effect even later can still pair the device.

Arming **Pair with ID** requests OFF for matching devices known to be lit and logs
`cleared ID on <n> device(s)`. What then counts as a press is in §3, Mode B. Unknown or failed
status reads do not count. Cancel ends that arm's participation.

While Pair with ID is running, the toggle can turn a light **off** but not **on**. A light that comes on
during an arm selects that device, so the plugin refuses the click, shows the real state again and logs
`ID light not turned on: Pair with ID is running and could pair this device`.
To flash a light, press Cancel on Deploy first. Cancel stops the walk. After a light is turned on,
**Pair with ID** can be armed again 10 seconds after that request ends (§3, Mode B).

The toggle also refuses **on** while another Deploy Kit holds the session (§13), because that light
could pair a device in the other plugin's walk. It logs
`ID light not turned on: another Deploy Kit holds the session`. Turning a light off always works.
**Other tools do not check the session.** Do not turn on ID lights with them during a walk: such a light
can still pair the wrong device.

ID is disabled on Cores — that endpoint has only ever been exercised against peripherals.

---

## 12. Emulator limits

**Discovery is normally silent in the Q-SYS Designer emulator**, because Designer itself
holds UDP port 2467 on your laptop. The plugin is listening correctly; nothing is being
delivered to it.

**So an empty device list in the emulator means nothing.** Save to Core and run there
before concluding anything about discovery.

---

## 13. Download Log is unavailable

The Utilities button reads `Download Log - unavailable` and stays disabled.
The log endpoint has no working target on the measured devices. The cause remains unresolved.
Use the debug output listed in Support (§21).

Was: "The actions themselves are still landing". Now: the device utilities and password actions are implemented.
Why: those controls perform the actions described in §19 and §20.

The header's Session button claims or releases the advisory lock between Deploy Kit instances.
Other tools, including QSC FastDeploy, do not honor that lock.
The field beside the button shows its state. A refused press writes its reason to the Activity Log.

Was: "Pressing it does nothing at all, and the state field beside it never changes. Ignore it."
Now: Session is active. Why: the lock coordinates writes between Deploy Kit instances.

---

## 14. Export Devices — taking an as-built record

**Utilities → Export Devices** writes everything the plugin currently knows about every
discovered device to two files on **this Core's own media drive**. It is the as-built record:
what was on the network, what it was called, what address it held, what firmware it ran, and
which design item it was paired to.

It is **read-only**. It never writes to a device, never renames anything, and never changes an
address.

### Pressing it

**One press. There is no arm-and-confirm.** Reboot and Set DHCP need two presses inside five
seconds; Export does not — it starts on the first press. (Set Static is also a single press.)

The button is **enabled whenever the plugin is idle and at least one device has been
discovered**, and it greys out **only while an export is running**. In particular:

- it works while the **session lock is held by another operator**, and
- it works while **discovery is paused**.

Neither of those gates it, because both exist to stop two Cores writing to one device — and an
export writes to no device. A record taken under either condition is **self-documenting rather
than refused**: the meta block records `discovery_paused`, and every row carries its own
last-seen age and its own `stale` verdict, so a reader can see exactly how much to trust it.

A press that arrives on the greyed-out button anyway — from a schematic pin or over QRC — is
**refused with a reason** on the **Last Export** field, and writes nothing:

```
an export is already running - wait for it to finish
no devices discovered yet - nothing to export
```

### How many devices it is validated for

Export is validated up to **100 devices**, which is the default **Device Count**. At that size it
is quick and costs the Core very little.

**If you raise Device Count above 200, do not press Export during a show.** Export builds the whole
record in one pass. On a Core, every script in the design shares a single processing thread, so on a
very large registry that pass is long enough to matter. Take the record before or after the event
instead.

Sizes above 200 are **not validated**. Nothing is known to fail there, and no site has reported a
problem — the work to confirm it simply has not been done. The default of 100 needs no thought.

### What it does while it runs

Before writing, the export **re-reads the devices whose design/firmware information is stale**
(older than five minutes, or never read). It reports observed progress on the Last Export
field — never a predicted finish time:

```
refreshing 3/11...
```

It does not wait forever. There is a deadline, and when it expires the export **writes anyway**
with the rows it could not confirm flagged. That is normal behaviour, not a failure:

```
2 of 34 still stale at deadline - wrote 34 devices to media/DeployKit_... + .json
```

### Where the files land

Both files go to the **`media/` root** of the Core. The filename provides the grouping. The name is:

```
DeployKit_<design>_<time>_<instance>.csv
DeployKit_<design>_<time>_<instance>.json
```

`<time>` is to the **minute**, and `<instance>` distinguishes two Deploy Kit blocks in the same
design. Both files share one basename and one timestamp: they are two renderings of one record.

⚠ **Two exports in the same minute OVERWRITE each other.** The name has minute resolution, so a
second press within the same minute lands on the same two filenames and replaces them, silently.
If you want to keep a record, either wait for the minute to turn over or copy the files off
first.

Use **Core Manager → Files** to retrieve files from the Core.
Deploy Kit's CSV and JSON exports were listed, downloaded and read.
In a recorded Core Nano 10.4.1 test, a Lua-created folder appeared beside Audio and Messages.
A file inside that folder downloaded byte-exact, including LF line endings and UTF-8 text.
The folder test used QR Jockey's probe.

### What is in the files

The CSV has a header row, one row per device, and a trailing meta block whose lines each begin
`#`. The JSON carries the same rows and the same meta. The meta records the export time, the
plugin version, this Core's key and name, the design name, the device count, how many rows were
still stale, whether discovery was paused, and where the inventory came from.

Per device you get the MAC, the discovered identity (name, part number, type, platform), every
address it announced, its firmware and the design it reports running, its interface
configuration, and the design-inventory item it is paired to.

`id_mode` is `true` for ON and `false` for OFF. An unknown state is an empty CSV cell or JSON
`null`; it does not mean OFF.

⚠ **Serial numbers are NOT exported.** That is not an omission to be fixed later — **no Q-SYS
source carries them.** Neither the devices' own announcements nor the design inventory contains a
serial number, so there is nothing to export. If you need serials, they have to come off the
labels.

Each row carries a **`stale`** column. `true` means *"this row's device information could not be
confirmed at export time"* — the device did not answer the pre-write re-read, or it had
disappeared from the network. The row's **last-seen age** tells those two cases apart.

### ⚠ Opening the CSV in Excel or Google Sheets — a spreadsheet may run a device's name as a formula

**This is a real risk and it has been accepted deliberately, so it needs to be understood rather
than worked around silently.**

A spreadsheet treats any cell whose text begins with `=`, `+`, `-` or `@` as a **formula** and
evaluates it on open. Device names in this file come off the network — they are whatever someone
typed into a device, and Deploy Kit exports them verbatim. A device named `=cmd|...` therefore
lands in the CSV as a cell a spreadsheet will try to execute.

**Quoting does not prevent this.** The file is correctly quoted to RFC 4180, and that is
irrelevant here: the spreadsheet strips the quotes while parsing and *then* evaluates what is
inside them. A well-formed CSV is just as exposed as a malformed one.

**Why the export does not defend against it:** the usual mitigation is to prefix such cells with
an apostrophe or a space. That would **change the exported value** — the file would no longer say
what the device is actually called, it would no longer round-trip, and the CSV would disagree with
the JSON for the same row. For an as-built record, a file that quietly alters the data it is
recording is the worse failure.

**So the mitigation is yours, and it is simple:**

- Prefer the **`.json`** file for anything automated. JSON has no formula concept and is not
  affected at all.
- If you must open the CSV in a spreadsheet, **import it as text** rather than double-clicking
  it (Excel: *Data → From Text/CSV*, and set the column type to Text; Sheets: *File → Import*
  and turn off *Convert text to numbers, dates, and formulas*).
- Treat a device name you did not expect as data, not as something to click through.

---

## 15. Above roughly 120 devices the design column refreshes slower than once a minute

The plugin reads **two devices at a time** and re-reads each one at most every **60
seconds**, deliberately, so that it never floods the network or the Core's single shared
script thread. That budget covers about **120 devices** per minute.

Past that, some rows show an older reading. The diagnostics card says so when you cross the
threshold:

```
NOTE: <n> devices exceeds the ~120 the design column can refresh each minute - some rows show an older reading. Pairing and discovery are unaffected.
```

**Discovery and every write are unaffected.** The design/firmware column lags, and it catches up
on its own. Devices that answer slowly lag more.

**Pair with ID is the one exception.** A device that does not announce its ID state is found only by
these same reads. With hundreds of such devices, a pressed ID button can take minutes to register.
Pair those devices by selecting them in the list instead.

---

## 16. Cancelling

**Cancel Pairing** stops a pairing. If nothing has been dispatched yet it logs
`cancelled by operator` and returns to idle immediately.

If an operation is already in flight, it logs
`cancel requested - waiting for the in-flight operation to settle` and waits — it does not
abandon the operation, because an abandoned write is exactly the `COMPROMISED` state §7
exists to keep you out of. Once it settles you get the real outcome.

A cancel that arrives after a rename has already landed reports `COMPROMISED`, not
`CANCELLED` — because the device *was* changed. Read the Devices page.

---

## 17. Devices the list cannot show — MAC-less announcements

Deploy Kit keys every device by its MAC address. Some Q-SYS devices announce **with no MAC at
all** — seen at a site running 9.10.2 firmware, where every device announced that way and the
Devices page stayed empty. Those devices are heard, but they cannot be listed, paired or written to.

The Status bar says so — `N device(s) hidden: QDP carries no MAC (registry keys on MAC)`, or
`No devices keyable: …` when nothing on the network can be keyed — and the diagnostics card on
Utilities names them:

```
MAC-less: 3 device(s) hidden - announcement carries no MAC (registry keys on MAC; seen at a 9.10.2 site)
  core-1 @ 192.0.2.8
  amp-08 @ 192.0.2.26
  amp-12 @ 192.0.2.108
```

Each line is the device's name and **the address this Core heard it on** — the address to give a
technician on site or to open in a browser. For a device with two network ports it can differ
from the LAN A address the device reports, because that one may be on a network this Core cannot
reach. A device this Core hears on two of its own networks can alternate between its two addresses,
exactly as the Devices page's IP column does.

- The card shows the first 7, sorted by address. `+N more` counts the rest; `+N+ more` means the
  plugin stopped counting at 128.
- `no IP` means the plugin has no IPv4 address to show for the device: none it heard the device
  on, and the first address the device announced is missing or not a plain IPv4 address. A
  device that announces no address still gets one: the address its announcements came from.
- `?` in place of a name means the announcement carried no name, or carried no identity at all (no
  device reference and no LAN A address). In that second case one line stands for every such
  announcement — the plugin cannot tell how many devices that is — and shows the address of the
  most recent one. Any name is withheld, because it belongs only to that last sender.
- A device drops off the list 60 seconds after its last announcement.

**Use Core Discovery Endpoint** (the cross-check on Utilities, §18) counts these devices
separately, as `N heard but MAC-less`. The plugin hears them, so they are not a multicast problem,
and the cross-check does not list them among the devices the Core sees and the plugin does not.

---

## 18. The Core cross-check line

**Use Core Discovery Endpoint** (Utilities) asks this Core for the devices it has discovered and
compares that list with the devices the plugin hears. The result is one line on the diagnostics
card, starting `core cross-check`. The check runs when you switch the toggle on and each time you
press **Refresh**. It only reports: it never adds a device to the Devices page and never writes
to a device.

| What the card says | What it means | What to do |
|---|---|---|
| *(no line)* | The toggle is off, or it is on and the check has not run since the plugin started. | If the toggle is on, press **Refresh**. |
| `core cross-check: no usable Core interface` | The plugin found no Core interface with a usable IPv4 address to send the query from. **Interface** may name a NIC that is not connected or has no address, or the Core's interface list could not be read. | Set **Interface** to `Auto`, or to a NIC that has an address. |
| `core cross-check: querying the Core...` | The check is running. Its result replaces this line. | Wait for the result. |
| `core cross-check failed: <reason>` | The query to this Core did not succeed. `<reason>` is one of the messages in §8, for example `unreachable`, or `read callback timeout` when the Core did not answer in time. | If it repeats after **Refresh**, report `<reason>`. |
| `core cross-check: rapidjson unavailable - cannot decode` | The Core answered, but this Core's Lua has no JSON decoder, so the plugin cannot read the reply. | Report it. |
| `core cross-check: response did not decode as JSON` | The Core answered, but the reply is not JSON the plugin can read. | Report it. |
| `core cross-check: unexpected response shape - <n> of <m> entries not a device record` | The Core's reply has changed shape: `<n>` of its `<m>` entries are not device records. Do not rely on the cross-check on this Core until it has been re-checked for this firmware. | Report it. |
| `core cross-check: unexpected response shape` | The reply has changed shape, as in the row above: it is not a list of devices. | Report it. |
| `core cross-check: unexpected response shape - <m> device(s) listed, none carrying an address (key renamed?)` | The reply has changed shape, as in the row above: the Core lists devices, but none has an address where the plugin looks for one. | Report it. |
| `core cross-check: <m> device(s), no discrepancy` | Every device the Core lists is on the Devices page. | No action. |
| `core cross-check: <m> device(s), none unheard; <k> heard but MAC-less` | The plugin hears every device the Core lists. `<k>` of them announce no MAC, so they are not on the Devices page. | Read §17 for the MAC-less devices. |
| `core cross-check: <n> of <m> device(s) the Core sees but we do not (multicast filtered?): <list>` | The Core sees `<n>` devices that the plugin neither lists nor hears. The likely cause is multicast filtering between those devices and this Core, or **Interface** set to a NIC they are not on. `<list>` names the first 7 as `<name> @ <address>` (`<name>` is `?` when the Core gives no name), then `+<x> more`. The line can end `; <k> heard but MAC-less` (§17). | If **Interface** names one NIC, set it to `Auto`. Then check that QDP multicast reaches this Core from each listed device's network. |

To report a line, send it with the details §21 lists.

Two readings need care. A reply that has changed shape to an empty object also reads
`0 device(s), no discrepancy`. On a network that has devices, treat that line as a changed reply.
An entry ending `@ no IP` in the multicast list can be a Core entry with no address. By
itself it is not evidence of a multicast fault.

## 19. JSON-API devices and utilities

Deploy Kit selects the configuration API from each device's announcement, rather than its firmware version.
Peripheral Manager devices use the JSON API. Other devices retain the legacy XML path.
Both support pairing, Set Static and Set DHCP. Reboot and ID use the existing device endpoints.
At Verbose level, the debug log identifies each request as `JSON API` or `legacy XML`.

The **Utilities → Device** picker selects the target for these actions:

| Control | Operation |
|---|---|
| Reboot | Press twice within five seconds. Verification uses a 240-second poll window. |
| Set DHCP | Press twice within five seconds. The device may return at another address. |
| Set Static | Press once. Pins the device at its current address, using its live mask and gateway. No address entry is required. |

`restart not confirmed after reboot request` means verification found no restart witness.
The device may have restarted between reads. Check its current state before deciding to retry.
`status unreadable at reboot verification timeout` means no usable status was available when
verification ended. Check the device and its connectivity.
At Verbose level, each reboot poll logs the HTTP code, parsed design uptime and witness state.

The **Last Action** field shows progress and the result.
The Deploy banner reports delayed writes while a utility action holds the lane.
One utility action runs at a time. A second action is refused with the running action's name.
Export Devices is not affected (§14).

For JSON Set Static and Set DHCP, success also requires a read confirming the requested addressing mode.
The settings write preserves fields the action does not change.
JSON pairing accepts a name of 1–63 ASCII letters, digits or hyphens, with no hyphen at either end.

### Device Password

**Utilities → Device Password** supplies the existing password for pairing and device utilities.
Enter it before an action on a protected device. Spaces are significant.
The plugin takes the password when the action starts. A change to the field during an action applies to the next one.
The plugin tries that password once per device per action and does not retry a rejected password.
If a mode-confirmation read requires a fresh session, the plugin can log in once more with the same captured password.

The field shows its value and remains filled between actions. A plugin restart clears it.
Password fields have no schematic pins, but QRC clients can read them while they hold values.
Passwords, cookies and login bodies are excluded from the plugin's logs.

The plugin attempts logout after each action.
If cleanup cannot close a session, the Activity Log appends `a login to <name> may stay open for up to 5 minutes`.
Last Action uses the shorter `login may stay open 5 min` clause.

### Configuration and login messages

| Message | Meaning and next action |
|---|---|
| `<name> is password-protected. Enter its password (Utilities page, Device Password) and press <action> again.` | Enter the existing password, then repeat the action. |
| `Password rejected by <name>` | The password was rejected. Check it before another attempt. |
| `<name> is locked after failed logins; try again in <N> s` | Wait for the displayed interval before another login. |
| `<name> has no free login sessions; close Designer or browser sessions to it` | Close those sessions before retrying. |
| `<name> accepted the login but returned no session` | The action stops. Allow the device session to expire before retrying. |
| `<name> refused the settings read (HTTP 401) but reports no password` | The replies disagree. Check the device in its web interface. |
| `<name> refused the login session` | A settings read rejected the new session. The action stops. |
| `<name> needs the new configuration API, but did not announce it` | The device rejected the legacy path. The plugin does not guess another API. Check its web interface and report the announcement. |
| `<name> changed configuration API during the operation; press it again` | The action stops rather than switching APIs mid-operation. |
| `<name> is not a valid device hostname` | Correct the inventory name to meet the JSON name rule above. |
| `<name>: settings could not be written back unchanged; nothing was sent` | The plugin could not preserve the settings. Report the debug output. |
| `<name> came back, but its mode reads <mode>` | The requested mode is unconfirmed. Read the device's configuration before repeating the write. |
| `<name> came back, but its mode could not be read` | The mode-confirmation read failed. Check the device before retrying. |
| `another device answered at its address (<MAC>); nothing was written` | A different device replied at that address. Wait for both to announce again, then repeat the action. |
| `<holder> holds this name and is password-protected; rename it from its own web page` | The plugin does not use the target password on a different device holding the name. |
| `rapidjson unavailable - <name> cannot be configured; nothing was written` | JSON configuration is unavailable on this Core. Report the Status fault. |

A failure before the changing request normally ends `nothing was written` for utilities, or
`reboot not sent` for Reboot. If a write gate closes during Reboot's uptime read, it reports
the gate's refusal directly; no reboot request is sent.
Pairing uses `nothing was written to this device`: a different device holding the name may already have been renamed.

---

## 20. Setting, changing and removing passwords

These actions apply to JSON-API devices only.
Use **Current Password**, **New Password** and **Confirm New Password** on Utilities.
These fields are separate from Device Password (§19).
New and Confirm must match exactly, using 8–64 printable ASCII characters. Nothing is trimmed.
Current, New and Confirm clear when the run finishes, on success or failure, and at plugin restart.
They also clear when the second press is refused because the device is legacy or busy, or cannot be configured from this Core.

### Set or change one device

1. Select the Utilities device. Its name appears in the picker.
2. For a protected device, enter Current Password. The field displays what you type.
3. Enter New Password and Confirm New Password. Both fields must contain the same value.
4. Press **Set Password**. Last Action reports that the action is armed.
5. Within five seconds, press it again. Success reports `password set on <name>` after a login proves the new password.

An unprotected device needs no Current Password.
The plugin checks protection before a login or password write.

### Remove one device's password

1. Select the Utilities device. Its name appears in the picker.
2. Enter Current Password. New and Confirm are not used for removal.
3. Press **Remove Password**.
4. Within five seconds, press it again. Success reports `password removed from <name>` after the device confirms it is unprotected.

### Set Password on Listed

1. Set Location and Model on Deploy. These filters define the inventory names eligible for the run.
2. Fill the password fields on Utilities. New and Confirm must match.
3. Press **Set Password on Listed**. The Activity Log shows the target count and a bounded name list.
4. After you check the list, press again within five seconds. The devices run one at a time.

This action needs no Utilities device selection.
Targets must be recent, non-Core devices matching this design's filtered inventory names.
Devices reporting another design are excluded. An unknown design is allowed.
Confirmation captures the list. Later arrivals are excluded, and each captured device is checked again before its first request.
If the target set changes between presses, the plugin disarms and asks you to arm again.

Legacy devices and protected devices with missing or rejected Current Password are skipped.
Other definite pre-change failures continue to the next device.
An uncertain password write or failed proof stops the run, leaving the remaining targets untouched.
Last Action shows `done <N>, failed <N>, skipped <N>, not touched <N>`.
When two listed devices share a name, each line shows it as `<name> (<MAC>)`.
The debug log records each result; Activity Log summaries limit the names and show an overflow count.
Other device writes wait for the whole run, including session cleanup.

### Password troubleshooting and recovery

| Message | Meaning and next action |
|---|---|
| `<name> gave an unexpected password-check reply` | The check established neither protected nor unprotected state. No login or subsequent settings/password write or reboot was sent. The action adds `nothing was written`, `nothing was written to this device`, or `reboot not sent`. Check the device's web interface. |
| `current password not entered; nothing was written` | Enter Current Password for a protected device or a removal. |
| `<name> has no password to remove; nothing was written` | The device is already unprotected. |
| `<name> uses the legacy configuration API, which has no device password here` | Manage the device through its supported tools. |
| `<name> may now require the NEW password` | The write or its proof was uncertain. Keep the new password and check the device directly. |
| `<name> may still require its password` | Removal was unconfirmed. Keep the current password and check the device directly. |

CAUTION: Keep the new password until the device accepts it.
If a proof fails, do not continue with other devices until you establish which password works.
If you lose the working password, recovery requires a factory reset of that device.
Use its reset procedure and restore its configuration afterwards. Deploy Kit cannot recover the password.

---

## 21. Support

- Support tickets: [freshavlabs.com/support](https://freshavlabs.com/support/)
- Website: [freshavlabs.com](https://freshavlabs.com)
- Email: [support@freshavlabs.com](mailto:support@freshavlabs.com)

Include with a request:

- Q-SYS Designer version
- Core model and firmware version
- Plugin version, shown under the plugin name in the header
- The message word for word, from the **Activity Log**, the **Deploy banner**, the **Status**
  bar or the diagnostics card
- For a problem with a device, the two files from **Export Devices** (§14)
- Debug output captured with `Debug_Level` set to `Verbose`
