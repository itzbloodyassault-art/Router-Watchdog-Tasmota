# Firmware Build Notes

The field-tested device ran a custom Tasmota 16.0.0 Lite build on an ESP8285N08 with 1 MB flash. The build included `USE_PING` and `USE_RULES`.

Minimal feature definitions to review in `tasmota/user_config_override.h`:

```c
#ifndef USE_PING
#define USE_PING
#endif

#ifndef USE_RULES
#define USE_RULES
#endif
```

Pin the exact Tasmota source tag/commit before building. The official Tasmota compiling guide recommends using `user_config_override.h` rather than editing `my_user_config.h`. It also notes that adding/removing features from non-base firmware variants may not be supported like the base `tasmota` environment. The exact environment and flags need to be recorded for each published binary.

ESP8285-specific upstream note: use Flash Mode DOUT. Tasmota's upstream repository warns against DIO/QIO/QOUT for ESP8285 builds.

Do not place SSIDs, passwords, API tokens, or device identifiers in this file or any public build configuration.
