# Test Plan

Run tests during a maintenance window. Keep the Sonoff powered and connected to the router's LAN/Wi-Fi while disconnecting only the WAN feed.

## Test 1 — healthy connection
- Ping both endpoints manually.
- Confirm either endpoint has Success > 0.
- Confirm `Event internet_ok` resets Var1, Var2, Var3 and RuleTimer2.
- Confirm relay stays ON.

## Test 2 — first recovery
- Disconnect only the WAN feed.
- Observe three consecutive scheduled check cycles where both endpoints have Success=0.
- Confirm Var1 increments 1, 2, 3.
- Confirm on the third failed cycle: Var3=1, Var2=1, RuleTimer2=3600.
- Confirm relay OFF then ON after approximately 10 seconds.

## Test 3 — cooldown and subsequent attempts
- Keep WAN disconnected.
- Confirm no additional relay change while RuleTimer2 is active.
- Confirm RuleTimer2 expiry clears Var2.
- Confirm the next failed monitoring cycle triggers restart number two.
- Repeat for restart number three.
- Confirm no fourth restart when Var3=3.

## Test 4 — internet restored
- Reconnect WAN.
- Wait for the next scheduled test.
- Confirm either ping succeeds and `Event internet_ok` runs.
- Confirm Var1=0, Var2=0, Var3=0, RuleTimer2=0.
- Confirm relay remains ON.
- Test a later outage and verify the allowance starts again from zero.

## Test 5 — watchdog reboot during outage
- During a controlled outage, restart the Sonoff itself.
- Confirm System#Boot resets volatile Var counters.
- Document that the three-restart limit resets after a Tasmota reboot in this implementation.
