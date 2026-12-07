# Sonoff Mini R2 Internet Watchdog (Tasmota)

A local, rule-based internet watchdog for a router or modem. It uses a Sonoff Mini R2 running a custom Tasmota build to test internet reachability and perform controlled router power recovery when repeated checks fail.

> **Project status:** Experimental / field-tested for the first recovery cycle. The monitoring, dual-ping decision, three-failure threshold, and first 10-second router power-cycle were observed working on the hardware listed below. The full 60-minute cooldown, second/third recovery attempts, and reset after a restored connection still need repeatable end-to-end validation before this should be described as production-ready.

## What it does

- Checks internet reachability every 5 minutes.
- Pings Google Public DNS (`8.8.8.8`) first.
- If Google does not respond, pings Cloudflare (`1.1.1.1`).
- Treats the check as successful if **either** endpoint responds to at least one of the four ICMP echo requests.
- Counts a failed monitoring cycle only when **both** endpoints report zero successful replies.
- After 3 consecutive failed monitoring cycles, power-cycles the router: relay OFF for 10 seconds, then ON.
- Enforces a 60-minute recovery cooldown.
- Allows a maximum of 3 automatic router restarts while the outage remains undetected as recovered.
- Resets the failure counter, cooldown lock, and restart allowance after a successful ping.

This is a best-effort local watchdog, not a high-availability or enterprise failover system. It does not replace a UPS, a second ISP connection, service-level monitoring, or human incident response.

## Tested setup

The initial field test used:

| Component | Tested value |
|---|---|
| Switch | Sonoff Mini R2 |
| MCU reported by Tasmota | ESP8285N08 |
| Flash reported by Tasmota | 1 MB |
| Firmware | Custom Tasmota `16.0.0(lite)` build |
| Required features | `USE_PING` and `USE_RULES` |
| Monitoring endpoints | `8.8.8.8` and `1.1.1.1` |
| Check interval | 300 seconds |
| Failed cycles before first restart | 3 |
| Relay OFF duration | 10 seconds (`Delay 100`) |
| Cooldown | 3600 seconds |
| Restart limit | 3 per detected outage, subject to the reboot caveat below |

Other hardware revisions, Tasmota versions, firmware variants, and router power supplies have not been tested by this project. Confirm the exact device and relay configuration before connecting a load.

## How the two rule sets work

### Rule1 — monitoring

1. On Tasmota startup, initializes the variables and starts `RuleTimer1` for 300 seconds.
2. Every time `RuleTimer1` expires, it restarts that timer and pings `8.8.8.8`.
3. If Google responds, emits `Event internet_ok`.
4. If Google has zero successful replies, starts a second ping to `1.1.1.1` using `Backlog` so its asynchronous ping result can be processed by a rule.
5. If Cloudflare responds, emits `Event internet_ok`.
6. If both endpoints fail, increments `Var1` and emits `Event internet_fail`.

`Ping4` sends four ICMP echo requests. A `Success` value greater than zero is treated as reachable. `Success: 0` means all four requests in that ping command failed.

### Rule2 — recovery

On `Event internet_fail`, it checks all three conditions:

- `Var1 >= 3`: at least three consecutive monitoring cycles have failed;
- `Var2 == 0`: the recovery cooldown is not active;
- `Var3 < 3`: fewer than three automatic restarts have been used.

If all conditions are true, Rule2:

1. Increments `Var3` (restart count).
2. Sets `Var2` to `1` (cooldown lock).
3. Starts `RuleTimer2` for 3600 seconds.
4. Turns the router relay OFF.
5. Waits 10 seconds.
6. Turns the router relay ON.

When `RuleTimer2` expires, the rule clears `Var2`, allowing a later failed monitoring cycle to initiate another recovery attempt. **The failure counter is not reset by a router restart**, so after the first three failures, a subsequent failed cycle after cooldown can trigger the next restart. A successful internet check resets all counters and cancels the cooldown.

After `Var3` reaches 3, the `Var3 < 3` condition prevents further automatic restarts until a successful ping resets the state.

## Important state and reboot behavior

Tasmota `Var1`, `Var2`, and `Var3` are RAM variables; they do not persist through a Tasmota reboot. `System#Boot` initializes all three to zero. Therefore, the three-restart limit is per uninterrupted Tasmota runtime/outage, not a durable lifetime counter. If the Sonoff itself reboots while the WAN is still down, the attempt count starts over. This is a known limitation of this version of the rules.

The Sonoff must remain powered while its relay switches the router's power. If the relay wiring also removes power from the Sonoff itself, the watchdog cannot run the recovery sequence.

`PowerOnState 1` configures the relay to turn ON after a cold power-up. Tasmota documents that `PowerOnState` does not apply to warm restarts; the saved relay state is restored on warm restart. Confirm this behavior with the actual device and load before relying on it.

## Requirements

- Sonoff Mini R2 (the tested unit reports ESP8285N08 and 1 MB flash).
- Tasmota firmware with `USE_PING` and `USE_RULES` compiled in.
- A working Wi-Fi connection from the Sonoff to the LAN router.
- The relay must switch only the intended router/modem power supply and must not interrupt power to the Sonoff itself.
- The router's WAN can be interrupted independently during testing (for example, by disconnecting the Ethernet WAN feed while leaving router Wi-Fi/LAN operating).

### Firmware build notes

The tested firmware was a custom Tasmota `16.0.0(lite)` build with `USE_PING` and `USE_RULES` enabled. Tasmota's official compiling guide recommends using `user_config_override.h` for custom compile options and warns that adding/removing features from non-base firmware variants may not be supported in the same way as the base `tasmota` environment. Reproduce the build against a pinned Tasmota source release/commit and verify the resulting firmware on your hardware; do not assume every precompiled Lite binary includes ping and rules.

Minimal feature definitions to review in `tasmota/user_config_override.h`:

```c
#ifndef USE_PING
#define USE_PING
#endif

#ifndef USE_RULES
#define USE_RULES
#endif
```

The exact tested build also omitted some optional features to fit the ESP8285 flash budget. Build flags and variant selection may need adjustment for the Tasmota source version being used. Do not put Wi-Fi SSIDs, passwords, device IDs, or other secrets in a public repository.

**ESP8285 note:** Tasmota's upstream repository specifically warns that ESP8285 builds support Flash Mode `DOUT`; do not select DIO/QIO/QOUT for this target. Check upstream build instructions before compiling or flashing.

## Fresh-device installation

These commands are for a fresh Tasmota device with no existing watchdog rules. Run them from the Tasmota web console. Install only after confirming that the relay and Wi-Fi are configured correctly.

### 1. Set relay behavior

```text
PowerOnState 1
```

### 2. Install Rule1 — internet monitoring

```text
Rule1 ON System#Boot DO Backlog Var1 0; Var2 0; Var3 0; RuleTimer1 300; RuleTimer2 0 ENDON ON Rules#Timer=1 DO Backlog RuleTimer1 300; Ping4 8.8.8.8 ENDON ON Ping#8.8.8.8#Success>0 DO Event internet_ok ENDON ON Ping#8.8.8.8#Success==0 DO Backlog Ping4 1.1.1.1 ENDON ON Ping#1.1.1.1#Success>0 DO Event internet_ok ENDON ON Ping#1.1.1.1#Success==0 DO Backlog Add1 1; Event internet_fail ENDON
```

### 3. Install Rule2 — recovery

```text
Rule2 ON Event#internet_ok DO Backlog Var1 0; Var2 0; Var3 0; RuleTimer2 0 ENDON ON Event#internet_fail DO IF ((VAR1>=3) AND (VAR2==0) AND (VAR3<3)) Backlog Add3 1; Var2 1; RuleTimer2 3600; Power1 0; Delay 100; Power1 1 ENDIF ENDON ON Rules#Timer=2 DO Var2 0 ENDON
```

### 4. Enable the rules and disable one-shot detection

```text
Backlog Rule1 1; Rule2 1; Rule1 4; Rule2 4
```

One-shot detection must be OFF so repeated failed checks can be counted. Tasmota documents `Rule<x> 4` as disabling one-shot detection.

### 5. Initialize the watchdog timer and counters

```text
Backlog Var1 0; Var2 0; Var3 0; RuleTimer1 300; RuleTimer2 0
```

The first automatic check starts after approximately 5 minutes. Later checks repeat on the 300-second RuleTimer cycle.

## Verification commands

Run each command individually in the Tasmota console:

```text
Rule1
Rule2
Var
RuleTimer1
RuleTimer2
Power
Ping4 8.8.8.8
Ping4 1.1.1.1
```

Expected initial state after installation:

| Item | Expected |
|---|---|
| Rule1 | ON |
| Rule2 | ON |
| Rule1 Once | OFF |
| Rule2 Once | OFF |
| Var1 | 0 |
| Var2 | 0 |
| Var3 | 0 |
| RuleTimer1 | approximately 300 seconds, counting down |
| RuleTimer2 | 0 |
| Relay | ON |

Do not run the `internet_fail` event manually on a live router: it can trigger a real power cycle.

## Test plan

Perform tests during a maintenance window. Do not interrupt a production connection without notifying affected users.

### Test A — healthy connection

1. Keep the WAN connected.
2. Wait for a scheduled check or run both `Ping4` commands manually.
3. Confirm at least one endpoint returns `Success > 0`.
4. Confirm `Event internet_ok` runs and `Var1`, `Var2`, and `Var3` are reset to zero.
5. Confirm relay remains ON.

### Test B — first automatic recovery

1. Keep the Sonoff powered and connected to the router's Wi-Fi.
2. Disconnect only the router's WAN connection. Leave the router's LAN/Wi-Fi and the Sonoff's supply powered.
3. Wait for three consecutive monitoring cycles where both endpoints report `Success: 0`.
4. Confirm `Var1` progresses to 1, 2, and 3.
5. On the third failure, confirm `Var3` becomes 1, `Var2` becomes 1, `RuleTimer2` starts at 3600, and the relay switches OFF then ON after 10 seconds.

A first restart normally occurs after three failed scheduled checks. If the WAN fails just after a scheduled check, the first failed check may not occur until the next 5-minute interval.

### Test C — cooldown protection

1. Keep the WAN disconnected after the first restart.
2. Confirm failed checks continue every five minutes but do not cause another restart while `RuleTimer2` is active.
3. Confirm the cooldown expires after 3600 seconds.
4. Confirm the next failed monitoring cycle can initiate restart number two.
5. Repeat to verify the third restart.
6. After `Var3` reaches 3, confirm no further restarts occur while both endpoints remain unreachable.

### Test D — internet restoration and reset

1. Restore WAN connectivity.
2. Wait for the next scheduled ping cycle (up to roughly 5 minutes, plus ping response time).
3. Confirm either endpoint succeeds and `Event internet_ok` runs.
4. Confirm `Var1=0`, `Var2=0`, `Var3=0`, and `RuleTimer2=0`.
5. Confirm the relay remains ON.
6. Test a second outage to verify the restart allowance begins again from zero.

### Field-test evidence

In the initial test on 2026-11-28, the console showed both endpoints failing over three checks. `Var1` advanced to 1, 2, and 3. Rule2 then set `Var3=1`, `Var2=1`, and `RuleTimer2=3600`; the relay went OFF at approximately 16:07:48 and ON at approximately 16:07:58. This confirms the first recovery cycle only. The complete cooldown and subsequent attempt tests should be recorded separately before claiming full validation.

## Troubleshooting

### Google fails but Cloudflare succeeds

This is treated as healthy connectivity. No restart should occur. The watchdog requires both endpoints to fail in the same monitoring cycle.

### Google fails but no Cloudflare result appears

Check that the Google-failure action contains `Backlog Ping4 1.1.1.1`, not a direct `Ping4 1.1.1.1`. Ping results are asynchronous; wrapping the second ping in `Backlog` allows its result to trigger the corresponding rule.

### Both pings fail but `Var1` does not increase

Inspect Rule1, Rule2, and the console output. Confirm Rule1 and Rule2 are enabled and one-shot detection is OFF (`Rule1 4` and `Rule2 4`). Confirm the Cloudflare failure event executes `Backlog Add1 1; Event internet_fail`.

### `Var1` reaches 3 but no restart happens

Check `Var2` and `Var3`. Recovery is blocked while `Var2=1` (cooldown active) or when `Var3>=3` (restart allowance exhausted). Confirm Rule2 is ON and its conditional rule was accepted.

### Device reboots during an outage

The current design stores counters in volatile `Var` values. On Tasmota startup, `System#Boot` clears the counters and restarts the timer. The attempt limit therefore resets after a Sonoff reboot. A future version could use persistent `Mem` variables, but that would require careful flash-write and recovery-state design and must be tested separately.

## Known limitations

- ICMP reachability is only a basic internet signal. It does not verify DNS resolution, HTTPS access, Tally, CCTV, VPN, or any specific business service.
- Some ISPs/networks may block or rate-limit ICMP. Validate the chosen endpoints on the actual ISP connection.
- The watchdog runs locally and has no built-in alerting or remote reporting in this configuration.
- The maximum-three-restart count is not persistent across Tasmota reboots because it uses `Var` variables.
- A successful ping between scheduled checks is not detected until the next scheduled check.
- A successful ping to either single public endpoint is considered enough to reset the outage state.
- Router restart may not fix an ISP-side outage or a hardware fault.
- This project does not provide WAN failover or guaranteed availability.

## Safety

The Sonoff Mini R2 switches mains voltage. Incorrect wiring can cause electric shock, fire, equipment damage, or death. Have mains wiring performed and inspected by a qualified electrician. Follow the exact device markings and manufacturer's documentation, use a suitable enclosure, maintain proper strain relief and protection, and confirm relay/load ratings for the router power supply. Never expose mains terminals or leave the installation accessible to users. Ensure the Sonoff itself remains powered when the router relay is OFF.

Test with the router's WAN feed disconnected, not by removing power from the Sonoff. The first recovery test will deliberately interrupt router power.

## Suggested repository layout

```text
sonoff-router-watchdog/
├── README.md
├── rules/
│   ├── rule1-monitoring.txt
│   ├── rule2-recovery.txt
│   └── fresh-install-commands.txt
├── docs/
│   ├── BUILD-NOTES.md
│   └── TEST-PLAN.md
├── examples/
│   └── first-recovery-console-log-redacted.txt
├── .gitignore
└── LICENSE
```

Do not commit Wi-Fi credentials, public IPs, MAC addresses, device IDs, or unredacted console logs. Do not upload a compiled Tasmota binary unless you have checked and met the upstream license/source-distribution requirements. Tasmota is GPL-3.0-only; keep upstream notices and source attribution, and identify the exact upstream tag/commit used for each build.

## Roadmap before a stable release

- [ ] Verify installation from a factory-reset Sonoff Mini R2.
- [x] Verify five-minute monitoring timer.
- [x] Verify Google-to-Cloudflare fallback ping.
- [x] Verify three consecutive failed checks trigger first power cycle.
- [x] Verify 10-second relay OFF interval from console timestamps.
- [ ] Verify 60-minute cooldown prevents another restart.
- [ ] Verify restart number two and three occur as expected.
- [ ] Verify no fourth restart occurs after the third attempt.
- [ ] Verify successful connectivity resets all state after one, two, and three attempts.
- [ ] Verify behavior after Sonoff reboot during an outage and document the reset of volatile counters.
- [ ] Test across more than one ISP/router and supported Tasmota build.
- [ ] Publish redacted logs and hardware/firmware details for each tested combination.

## Upstream documentation

- [Tasmota Rules](https://tasmota.github.io/docs/Rules/)
- [Tasmota Commands](https://tasmota.github.io/docs/Commands/)
- [Tasmota PowerOnState](https://tasmota.github.io/docs/PowerOnState/)
- [Tasmota compiling guide](https://tasmota.github.io/docs/Compile-your-build/)
- [Tasmota firmware builds](https://tasmota.github.io/docs/Firmware-Builds/)
- [Tasmota upstream repository and license](https://github.com/arendst/Tasmota)

## Disclaimer

Provided as an educational and experimental project. Use at your own risk. No uptime, recovery, compatibility, or safety guarantee is made. Test thoroughly on non-critical equipment before deployment.
