# Working on the charging controller

This repository separates a pure charging policy from the adapter that reads
the inverter/cloud and issues charger commands. Preserve that boundary. Read
README.md, the relevant tests and the current diff before changing behaviour.
Historical household settings are not universal defaults or live configuration.

## Development loop

- Put allocation, timing and state-machine rules in `charge_policy.py`, without
  network, MQTT, files or wall-clock reads. Pass an explicit time to `step()`.
  `poll.py` owns observation, conversion, HA entities and command execution.
- Reproduce a policy change with the fake clock/site in
  `tests/test_charge_policy.py`. Show the intended command sequence and outcome,
  not just the final status string. Test the baseline and the candidate when
  fixing a regression, then run the full policy suite.
- Keep changes scoped. A telemetry or authentication repair does not authorize
  tariff, schedule, current-cap, battery-priority or override changes. Discuss
  a new dependency, persistent state or materially different control policy
  before implementing it. Do not add a recovery journal to solve an ordinary
  retryable observation failure.
- This is a public repository. Keep real accounts, keys, inverter serials,
  charger identifiers, site configuration and household logs out of commits,
  fixtures and reports. Use synthetic observations and existing private deployment
  notes for site-specific settings. Preserve unrelated work and check the remote
  before publishing.

## Policy contracts

- `Flows.grid_w` is positive for export and negative for import;
  `battery_w` is positive for charging and negative for discharging. Preserve
  units and signs through the adapter. A sign error changes real power allocation.
- Solar allocation follows configured priority and reserves the configured
  battery share. Respect start/stop SOC thresholds, settling, averaging,
  sustained-surplus delays, dip holds and restart spacing. Use learned watts
  per amp where available and the configured fallback otherwise. Preserve
  charger-reported current limits and the distinction between solar/night caps.
- Battery-first does not mean battery/grid draw is impossible in every mode.
  Configured `min_cover` permits partial solar before the cutoff; night and
  Unrestricted deliberately allow other supply. Preserve these explicit modes
  rather than silently replacing them with a different interpretation.
- A brief late-day cloud should not latch charging off until tomorrow: normal
  restart rules still apply after the fast stop. An unplugged car, a connected
  car refusing charge, a full car and missing telemetry are different states.
  Reset learned state only at the appropriate transition.
- Evaluate windows in the configured timezone using timezone-aware datetimes.
  Check start/end boundaries, midnight and DST transitions when changing time
  behaviour. The inverter's TOU clock and schedule are separate from this policy;
  the poller does not configure battery standby. Do not equate their windows or
  remove a deliberate clock-error margin without an agreed policy change.
- Night mode keeps chargers enabled for a later plug-in, within device caps.
  The solar-enable switch does not suppress night charging. Unrestricted has
  its own expiry and returns to solar rules when it ends. Its state is not
  persisted across a process restart. Keep those distinctions visible in tests.

## Missing data and command evidence

- Preserve raw missing power as unknown. Do not publish it as a measured zero
  or infer that the car is full/disconnected from a missing sample. At the
  current revision the adapter estimates commanded current × configured voltage
  for an enabled charger with missing power (zero when disabled), to avoid
  inventing spare solar or an idle/full car. That is a policy estimate, not a
  measurement. Changes to this fallback need explicit tests and impact review.
- A whole inverter/charger read failure currently skips the cycle; it does not
  establish the devices' state or automatically turn them off. Do not claim a
  fail-safe shutdown that the code does not implement. Recovery of the poller
  alone does not prove a disconnected charger can charge.
- For adapter changes use fake inverter/cloud clients and MQTT entities,
  including authentication/token storage. Cover missing channels/usage, refusing
  versus unplugged status, command errors and recovery without real credentials.
  The existing policy suite does not establish that adapter coverage already exists.
- Keep resend limits and settle delays; do not create uncontrolled command loops.
  An API call, logged requested state or running process is not evidence of
  delivered charging power. Report requested, acknowledged and observed outcomes
  separately, and identify the observation window.

## Checks and operational boundary

From this root, in an environment with `pytest` and `pytz`:

```sh
python -m pytest -q -p no:cacheprovider tests
```

These tests use a synthetic site and clock; they need no inverter, Emporia
account, MQTT broker or Home Assistant. For changed Python code, also run the
applicable lint/format/syntax gates in `.github/workflows/ci.yml`. Preserve the
declared supported Python versions. Do not weaken a policy assertion to accept
a changed schedule or power flow without explaining the intended behaviour.

`poll.py`, including `--dry-run`, is not an offline test. Dry run suppresses
charger commands and MQTT publication but still authenticates and reads live
devices/cloud, may refresh the token file, and can write logs. Use it only in
an explicitly agreed live check. Do not run a second command-producing instance.
Do not start/restart services, deploy an image or alter inverter settings as
part of routine tests or documentation work.

Before an authorized deployment, identify the exact source/image, current
configuration and rollback; use the existing deployment workflow. A restart
resets in-memory timers, learned state and overrides. Verify the affected
household function over the relevant window, without silently changing its
schedule. Keep unit-test results, deployed revision, live telemetry and a
confirmed charging cycle as separate evidence in the handoff.
