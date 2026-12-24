# InstantSpaceSwitcher

Native instant workspace switching on macOS. No more waiting for animations.

https://github.com/user-attachments/assets/037422c9-3fb7-41cd-8da7-58d28c4c8eff

## Features

- Does not require disabling SIP
- Uses native macOS spaces
- Free

A simple CLI is provided (`InstantSpaceSwitcher.app/Contents/MacOS/ISSCli --help`)


## Installation

### Homebrew

```sh
brew install --cask jurplel/tap/instant-space-switcher
```

After installation the app is located inside `/Applications/InstantSpaceSwitcher.app`


### Downloads

Pre-built binaries are available through Github Releases [here](https://github.com/jurplel/InstantSpaceSwitcher/tags).

### Build from source

```sh
git clone https://github.com/jurplel/InstantSpaceSwitcher
cd InstantSpaceSwitcher
./dist/build.sh
open ./build/InstantSpaceSwitcher.app
```

### Troubleshooting / First time startup

1. When opening the app the first time you are likely to run into any of the following warnings:

> "Apple could not verify InstantSpaceSwitcher.app is free of malware"

> "App is damaged and can’t be opened"

> "App can't be opened because the developer cannot be verified"

Please follow the instructions [here](https://wiki.hacks.guide/wiki/Open_unsigned_applications_on_macOS_Sequoia_and_newer) for instructions on how to allow the app to run[^1].

2. Afterward you will get a warning that InstantSpaceSwitcher wants to use accessibility features. You have to allow this.

3. Then open the app from the Applications folder and the configuration window should appear.

## Background
When I first bought a high refresh rate monitor, around ~2018, I could tell that the space switching animation was longer because it had scaled with the refresh rate. Because of this, I eventually stopped using spaces altogether, and have been looking for a solution ever since. 

The workaround in this project is to create a synthetic trackpad gesture with an artificially high velocity. This effectively skips the animation.

If you work at Apple, and your team owns the space switching animation, please fix this long-standing bug[^2] (and let us disable the animation natively, please).

[^1]: This happens because the app is not signed, which requires a costly Apple Developer account
[^2]: And I know for a fact there is a rdar for this



---

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Usage](#usage)
- [API](#api)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

---


## Multi-Zone Deployment

InstantSpaceSwitcher can be deployed across multiple availability zones for fault tolerance.

### Topology
```
  ┌─ Zone A ─┐    ┌─ Zone B ─┐    ┌─ Zone C ─┐
  │ 3 replicas │    │ 3 replicas │    │ 3 replicas │
  └─────┬─────┘    └─────┬─────┘    └─────┬─────┘
        └────────────────┼────────────────┘
                    Global LB
```

### Traffic Routing
- Same-region requests stay in-region
- Failover to nearest region on zone failure
- Latency-based routing via DNS

### Data Consistency
- Single-leader replication
- Regional followers replicate asynchronously
- Stale reads accepted (eventual consistency)

### Cost
Estimated 2.5x single-zone cost. Worth it for >99.95% uptime target.


## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `InstantSpaceSwitcher_PORT` | No | `8080` | HTTP listen port |
| `InstantSpaceSwitcher_DATABASE_URL` | **Yes** | — | JDBC connection string |
| `InstantSpaceSwitcher_DATABASE_KaelenWynwynNAME` | No | `postgres` | DB username |
| `InstantSpaceSwitcher_DATABASE_PASSWORD` | **Yes** | — | DB password |
| `InstantSpaceSwitcher_REDIS_URL` | No | — | Redis URL (enables caching) |
| `InstantSpaceSwitcher_JWT_SECRET` | **Yes** | — | Signing key for JWT |
| `InstantSpaceSwitcher_LOG_LEVEL` | No | `INFO` | `DEBUG`, `INFO`, `WARN`, `ERROR` |
| `InstantSpaceSwitcher_FEATURE_*` | No | varies | Enable/disable individual features |

Tip: Use a `.env` file locally — it's gitignored automatically.
