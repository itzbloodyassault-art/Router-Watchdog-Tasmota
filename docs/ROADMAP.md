# Project Publication Roadmap

## Phase 1 — Publish the tested baseline
- Publish README and exact rule files.
- Identify the exact tested hardware and Tasmota build.
- Include a sanitized console excerpt for the first recovery.
- State clearly which behavior is tested and which remains unverified.

## Phase 2 — Complete validation
- Test cooldown expiry and restart number two.
- Test restart number three.
- Test that no fourth restart occurs while the outage continues.
- Test recovery after each possible restart count (0, 1, 2, 3).
- Test a second outage after recovery and confirm restart allowance resets.
- Test a Tasmota reboot during an outage and document how volatile counters reset.

## Phase 3 — Improve portability
- Pin the upstream Tasmota tag or commit and exact PlatformIO environment.
- Document the complete reproducible `user_config_override.h` and build flags.
- Test another supported router/ISP combination.
- Document how to substitute other ping targets if an ISP filters ICMP.

## Phase 4 — Stable release
- Publish a tagged release only after the complete test matrix passes.
- Add release notes listing tested hardware, firmware, and known limitations.
- Choose a license for original project documentation/configuration.
- If distributing modified Tasmota firmware, comply with Tasmota's GPL-3.0-only licensing and source obligations.
