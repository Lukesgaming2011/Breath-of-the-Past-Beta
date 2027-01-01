# Beta 1.0 test status

**Normal candidate LL450** displays **Beta 1.0** and **DS Build 209**. The filename and hash identify the tested build. This is a record of locally tested bytes, not a download.

| Reference | Value |
| --- | --- |
| File | `LL450.nds` |
| Size | 302,506,048 bytes (288.49 MiB) |
| SHA-256 | `76d1f2c9ce96ebb512c6046a39911ad9dc4d48978350719ebb14432eacff3e06` |
| Platform target | Nintendo DS and DS Lite in original DS mode |
| Emulator | Local melonDS software renderer, native resolution, JIT disabled |
| Exact hardware and loader | Pending a qualified test on the normal image |

## What was measured

The 26 checks include 20 timed field cases, one title and opening check, four virtual save and recovery checks and one comparative privacy scan. Several tests begin at prepared checkpoints. Each result applies to its tested path.

| Metric | Observed maximum | Project limit |
| --- | ---: | ---: |
| Logical triangles | 2,036 | 2,048 |
| Submitted vertices | 4,038 | 6,144 |
| Measured ARM9 work per field update | 542,592 cycles | 558,000 cycles |
| Reserved RAM | 3,496,088 bytes | 3,500,000 bytes |

The highest geometry counts include the opening. That test did not time field updates. Both prepared blessing paths reached the rooftop story and flight. Other tests covered the ice bypass, entrance, intended Cryonis solution, bomb route, map controls, movement and isolated transitions. With disposable emulator storage, Continue and death recovery selected the newest valid record, fell back from a damaged newest record and restored a manual record.

## Separate DS Lite diagnostic

A short automated run used three prepared positions. It finished the cabin, fourth-orb and rooftop checks through the glider award. All 32 final counters and the event checksum were verified. Of 114 transmitted packet positions in the saved export, 98 were received. Repeated transmissions filled the summary gaps. One live sample remains missing.

| Observation | DS Lite result |
| --- | ---: |
| Display-underflow intervals | 634 |
| Updates above the work limit | 6,740 / 8,160 |
| Peak measured work | 899,200 cycles |
| Late swaps and busy timeouts | 0 |
| Latched geometry overflow | None observed |

An affected display interval can contain multiple bad lines. The fourth-orb section fell from 531 affected intervals to 98 across two tests. Both ladder sections recorded zero during the climb. The rooftop dialogue and award windows still accounted for 465 intervals. The previous test idled at the talk prompt, so the two whole-run totals do not measure the same gameplay. The diagnostic ended before flight and did not exercise ordinary game saves.

## What remains

The timing target is one game update every two vertical refreshes. The local renderer does not reproduce the DS display-underflow counter. An emulator result cannot establish physical performance. A separate timing diagnostic cannot qualify the normal game or its save writes.

Before calling the game hardware-tested, run an isolated normal profile on a documented device and loader. Verify startup, manual and automatic saving, a full restart, recovery, the four trials, both blessing routes, the rooftop award and the first glide. Collect a matching complete physical timing receipt and record packet loss, route proof, display faults, geometry alarms, late work and swaps separately. A missing sample is unknown. Do not assign a successful result to a route that only reached the end of its clock.

[Known issues](KNOWN_ISSUES.md) · [Reporting](REPORTING.md) · [Release notes](../RELEASE_NOTES.md)
