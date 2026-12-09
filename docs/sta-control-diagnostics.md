# STA control diagnostics

The firmware includes two separate mt76 changes:

- `0012`: optional host-side timing diagnostics. Recording is **off by default**.
- `0013`: station packet counts from the firmware MSDU counters with NPU offload.
  Per-radio survey and MAC counters retain their existing work cycle.

These changes were introduced in mt76 package release 12. They do not move
authentication or reconnection into the NPU. The diagnostic patch retains beacon thresholds,
watchdog ordering, RX budgets, DMA ownership and recovery behavior.

Patch `0012` includes the NAPI admission correction introduced in mt76 release 14.
Earlier builds
recorded scheduling attempts even when NAPI rejected them, which could leave
a stale timestamp and overstate a later wait. Treat earlier wait maxima as
provisional; they do not by themselves prove CPU contention or a stalled queue.

## Beacon-loss threshold

Patch `0020` makes the STA beacon monitor wait 20 beacon intervals instead of 7
before it reports beacon loss, about 2.2 s instead of 0.77 s at 100 TU. Some
upstream APs skip beacons for one to two seconds while still serving the
station; with 7 intervals each such gap became a local reason 4 disconnect.
The kernel warning and event 2 below report the new threshold in ms. Losing
the AP is still detected, about 1.4 s later than before.

## Enable and read

The files are under the shared radio's mt76 debugfs directory. Verify the PHY
name on your device before using this example. The kernel needs debugfs;
kernel ftrace support is not required.

```sh
diag=/sys/kernel/debug/ieee80211/phy0/mt76
echo 1 > "$diag/sta_control_diag_enable"
cat "$diag/sta_control_diag"
```

Record snapshots during a short reproduction window. To stop recording and
retain the final snapshot:

```sh
echo 0 > "$diag/sta_control_diag_enable"
cat "$diag/sta_control_diag"
```

A transition from disabled to enabled clears the previous session. Writing 1
while already enabled does not clear it. The enable file accepts only 0 or 1.
The buffer holds 256 events, about 9 KiB including queue counters per device.
Older events are overwritten; `total` and `overwritten` expose this explicitly.
Read periodically if the observation must cover a longer reconnect sequence.
Reads copy a coherent snapshot without consuming it. Recording adds timing and
locking overhead while enabled, so compare results with recording disabled too.

No packet payload, SSID, MAC address, key or password is stored in this buffer.
Normal wpa_supplicant/kernel logs may still contain peer identifiers. Keep raw
captures local and include the image identity and collection time. Collect both
SSH logs and UART console output for a router investigation, noting any transport
failure. Compare `ts_ns` with monotonic uptime, not an NTP-adjusted wall clock.

## Output

The header gives the recording state, monotonic session start, event count and
overwritten count. Each queue row contains:

`queue polls budget_hits wait_max_us run_max_us`

`budget_hits` counts polls that consumed their budget; it is not a drop counter.
With patch `0012`, wait time starts after an instrumented scheduling request acquires
NAPI ownership, before dispatch to the poller, or at the previous budget-exhausted
poll. Rejected attempts do not start or change a timestamp. A fresh accepted
request replaces any timestamp left by a cancelled instance. This order also
prevents a threaded poll on another CPU from starting before its timestamp.
It excludes time before the IRQ/tasklet reaches the request. An internal repoll
without an instrumented admission or a budget timestamp contributes no wait
sample; a zero wait maximum does not prove zero scheduling latency. Pauses for
recovery can also contribute to a wait and must be correlated with reset logs.
Run time measures the poll body before completion/IRQ re-enable, including any
preemption during it. Wait/run events enter the ring only at 2,000 us or above;
the counters and maxima also cover shorter polls.

For the pinned mt76 version, relevant queue IDs include 0 (main RX), 1 (WM MCU),
2 (WA MCU), 6 (band2 RX), 18 (RRO RXDMAD completion), and 19/20 (NPU host RX).
Use `enum mt76_rxq_id` when comparing another driver version. An MCU event queue
must not be assumed to carry every received beacon or EAPOL frame.

Event columns are:

`seq ts_ns event band a b c result`

`band=-1` means a device-wide or queue event. `ts_ns` is the host's observation
time, not a timestamp measured over the air. Event meanings are:

| ID | Event | a | b | c | result |
|---|---|---|---|---|---|
| 1 | Matching associated STA beacon RX | link ID | 0 | 0 | 0 |
| 2 | Beacon-loss decision | link ID | age ms | threshold ms | 0 |
| 3 | MAC work entry | 0 | 0 | 0 | 0 |
| 4 | MAC work before beacon check | initial device mutex wait us | work elapsed after initial lock acquisition us | 0 | 0; `-ECANCELED` if MCU reset caused an early return |
| 5 | MCU command completion | command ID | MCU mutex wait us | preparation/send/response/retry us | command return code |
| 6 | Slow NAPI admission | queue ID | wait us | 0 | 0 |
| 7 | Slow NAPI poll | queue ID | run us | processed count | budget |
| 8 | Control TX submitted to mt76 | frame control | link ID | EAPOL flag | 0 |
| 9 | Control RX decoded | frame control | RX flags | 0 | 0 |
| 10 | STA state callback requested | old state | new state | interface type | 0 |
| 11 | Device-wide STA poll completed (not recorded since mt76 2026-12-08) | elapsed us | 0 | 0 | first query error, or 0 |

TX/RX control events cover authentication, association/reassociation and
deauthentication/disassociation at the instrumented driver paths. TX also marks
EAPOL when it reaches that callback. They do not prove RF delivery, successful
authentication, reception of every EAPOL frame or completion of the requested
STA state change. Use wpa_supplicant and mac80211 events for the full protocol
timeline. MCU timings cover the common skb-based command path, not an
independent firmware-side clock or every chipset-specific transport.

## Station polling

Since mt76 2026-12-08, mt76 itself asks for the station statistics that the
firmware reports for every band at once from the MAC work of the first running
band only: airtime, byte counters and the RSSI of the stations on the poll list.
Each band still asks for the TX rates. Patch `0013` adds the MSDU packet
counters on NPU systems, as mt76 does with WED. The device-wide poll interval,
error backoff and STA poll event 11 of earlier builds are gone.

The RSSI query keeps the device mutex while it waits for the firmware, so
event 4's second duration is again time with the mutex held. Completion of the
asynchronous ALL_STA requests does not establish that every firmware statistics
event has already arrived.

Disabled collectors are gated at their call sites by a shared static key and
a per-device enable flag. Enabling another adapter does not enable this one's
collector. On kernels with jump labels, the globally disabled gate avoids the
out-of-line collector call and per-device flag load. Kernels without jump labels
use the normal conditional fallback. Teardown drops the device's key reference.

The buffer can show where host processing waited. It cannot by itself establish
whether a missing beacon originated at the AP, over the air, in firmware, or in
the host RX path. Firmware build and device A/B tests are still required before
claiming that these changes resolve a specific disconnect.
