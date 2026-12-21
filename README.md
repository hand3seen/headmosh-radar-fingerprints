# Headmosh Radar: edition fingerprints

Public, independent timestamps for [Headmosh Radar](https://radar.headmosh.com/) editions.

When an edition is frozen, its file's SHA-256 fingerprint is added to `fingerprints.txt` and pushed here.
GitHub records when each push happened, so anyone can check that an edition existed, unchanged, by that time.

**Check an edition yourself:**

```
curl -s https://radar.headmosh.com/editions/ed-017.json | shasum -a 256
```

The result must match the line for `ed-017` in `fingerprints.txt`.

This repository holds fingerprints only: no stories, drafts or data.

**Note on ed-001 to ed-017:** these were added together on Dec 21, 2026, when this repository started. For them, this
repository proves only that they existed unchanged by Dec 21, 2026. From ed-018 on, each fingerprint is pushed when the
edition is frozen.
