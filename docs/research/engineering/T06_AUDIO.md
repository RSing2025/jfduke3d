# T06 — Audio architecture

Status: initial static-source audit; not a complete implementation audit.

## Verified evidence
getsound checks sound/device validity, opens named resource and caches selected small sounds (under 12288 bytes) or selected first-level sounds; precache iterates sounds and services events periodically.

[Source: premap.c lines 241–340](https://github.com/RSing2025/jfduke3d/blob/master/src/premap.c#L241-L340)

## Proposed STATION ZERO design
Event-driven sound IDs, preload common combat cues and budget simultaneous voices; positional audio design to be validated.

## Proposed acceptance tests (not run)
Missing sound does not crash; shot cue occurs once; load-time audio memory measured.

## Open evidence
Mixer, positional attenuation and priority algorithms not audited.

No Station Zero code inspected or altered for this entry. Do not copy source without license review. Source line links track master and can drift.
