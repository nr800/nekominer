# nekominer

CUDA GPU miner.

```
  /\_/\
 ( o.o )  nekominer
  > ^ <
```

## Supported Algorithms

| Algorithm | Coin | Dev Fee |
|-----------|------|---------|
| `quantus` | Quantus (QTC) | 1% |
| `btxv4` (alias `btx`) | BTX | 2%, **0% on ninjaraider** |
| `equihash192_7` | Ycash (YEC) | 2% |
| `equihash144_5` | NULL | 2% |
| `exfer` | Exfer (EXFER) | 10% |
| `poscan` | Numen (NUMN) | 2% |
| `cmfd` | CMFD | 2% |
| `vela` | Vela (VELA) | 3% |
| `sha3_256` | RigorChain | 2% |
| `blake2b_prox` | Proxima (PROX) | 1% |
| `pearl` | Pearl (PRL) | 0.5% |

<details>
<summary>Deprecated algorithms</summary>

| Algorithm | Coin | Last supported |
|-----------|------|----------------|
| `blake3` | Qado (QADO) | [v0.11.41](../../releases/tag/v0.11.41) |
| `vecnohash` | Vecno (VE) | [v0.17.0](../../releases/tag/v0.17.0) |

</details>

<details>
<summary>Benchmarks</summary>

| Card | Algorithm | Coin | Hashrate | Core¹ | Mem² | Power |
|------|-----------|------|----------|-------|------|-------|
| RTX 3070 | `equihash192_7` | Ycash (YEC) | ~51.5 Sol/s | 1710 +150 | stock | ~147 W |
| RTX 3070 | `exfer` | Exfer (EXFER) | ~973 H/s | 1710 +150 | +2000 | ~119 W |

<sub>¹ Core = locked SM clock + offset (MHz): lock at 1710, add +150 — holds the clock at lower voltage (less power).</sub><br>
<sub>² Mem = GDDR6 transfer-rate offset: `stock` = no OC (boosts to ~6801), `+2000` = memory overclock.</sub><br>
<sub>Per-card values; RTX 3070 rows = average of 8× (driver 590).</sub>

<details>
<summary>Deprecated algorithms</summary>

| Card | Algorithm | Coin | Hashrate | Core | Mem | Power |
|------|-----------|------|----------|------|-----|-------|
| RTX 3070 | `blake3` | Qado (QADO) | ~4.3 GH/s | — | — | — |
| RTX 3070 | `vecnohash` | Vecno (VE) | ~44 MH/s | 1710 +150 | stock | ~138 W |

<sub>blake3 from earlier builds (OC not benchmarked).</sub>

</details>

</details>

## Usage

```bash
./nekominer -a <ALGO> -o <POOL> -u <ADDRESS>.<WORKER>
./nekominer --help
```

Choose `-a` from the table above. Per-algorithm pool URLs, connection examples, and
HiveOS flight sheets are in the sections below; pools shown with `ssl://` need the prefix.

Replace `<ALGO>`, `<POOL>`, `<ADDRESS>`, `<WORKER>`, `<TOKEN>` and `<PASSWORD>` with your values.
Commands are shown on one line. In HiveOS flight sheets, `%WAL%` and
`%WORKER_NAME%` are filled in automatically; replace `<TOKEN>` and `<PASSWORD>` manually.

**HiveOS:** create a **Custom Miner** flight sheet with installation URL
`https://github.com/nr800/nekominer/releases/download/v0.22.3/nekominer-hiveos-0.22.3.tar.gz`
and pick the algorithm in *Extra config arguments*. Ready-made per-pool flight sheets are below. The os.dog package is at the bottom.

## Requirements

- NVIDIA GPU (Compute Capability 6.0+: Tesla P100 and newer)
- Linux x86_64
- NVIDIA Driver 525+

---

## NVIDIA overclocking

More examples: [NVIDIA overclock controls](nvidia-oc.md).

OC settings apply to all algorithms. Without OC arguments, GPU settings are unchanged.
Clock values below are examples, not recommendations for every GPU.

### Inspect current settings

```bash
./nekominer --oc-info -d 0
```

### Validate without applying

```bash
sudo ./nekominer -d 0 --lock-cclock 1560 --lock-mclock 405 --oc-dry-run
```

### Apply settings and exit

Without `-a`, settings are applied once and retained; mining does not start.

```bash
sudo ./nekominer -d 0 --lock-cclock 1560 --lock-mclock 405
```

### Mine with OC and restore settings on exit

```bash
sudo ./nekominer -a <ALGO> -o <POOL> -u <ADDRESS>.<WORKER> -d 0 --lock-cclock 1560 --lock-mclock 405 --cclock 180 --oc-exit restore
```

### Set different values per GPU

Values follow the order of `-d`: GPU 1 first, then GPU 0.

```bash
sudo ./nekominer -a <ALGO> -o <POOL> -u <ADDRESS>.<WORKER> -d 1,0 --lock-cclock 1650,1560 --lock-mclock 6001,810 --cclock 180.125,150 --mclock 500,0 --pl 150,120 --fan 65,auto
```

### Reset selected GPUs and exit

```bash
sudo ./nekominer --reset-oc -d 0
```

| Argument | Meaning |
|----------|---------|
| `--lock-cclock` | Fixed core clock, MHz |
| `--lock-mclock` | Fixed memory clock, MHz |
| `--cclock` | Public core offset, MHz |
| `--mclock` | Memory offset, integer MHz in NVML units |
| `--pl` | Power limit, W |
| `--fan` | Fan percentage or `auto` |
| `--oc-exit` | `restore` (default), `reset` or `keep` |

One value applies to all selected GPUs; lists must have one value per GPU.
Use a quoted `'*'` to skip a GPU setting. Explicit unsupported requests fail
before settings are applied.

With a mining command, `restore` restores previous settings changed by this invocation; `reset` resets
those controls to defaults; `keep` leaves them applied. Failed application rolls
back even with `keep`. `--reset-oc` alone resets all supported controls on the
selected GPUs and keeps that reset. Restoration cannot run after SIGKILL, a driver
crash or power loss.

Memory clocks below 810 MHz require the private P-state support qualified on
NVIDIA driver **615.78.08**. Other driver versions reject these requests.
Fractional core offsets require NvAPI; voltage is read-only telemetry.
Hardware validation was read-only; setters were tested with a fake driver.

## Blake2b Prox — Proxima (PROX)

Dev fee: **1%**.

```bash
# ninjaraider (TLS)
./nekominer -a blake2b_prox -o stratum+ssl://ninjaraider.com:45111 --pool-proto ninja -u <ADDRESS> --worker <WORKER>

# ninjaraider (TCP)
./nekominer -a blake2b_prox -o stratum+tcp://ninjaraider.com:45110 --pool-proto ninja -u <ADDRESS> --worker <WORKER>
```

<details>
<summary>PROX ninjaraider nekominer</summary>

```json
{
  "name": "PROX ninjaraider nekominer",
  "items": [{
    "coin": "PROX",
    "miner": "custom",
    "miner_config": {
      "url": "stratum+ssl://ninjaraider.com:45111",
      "miner": "nekominer-hiveos",
      "template": "%WAL%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a blake2b_prox --pool-proto ninja --worker %WORKER_NAME%"
    }
  }]
}
```
</details>

```bash
# ariabrain
./nekominer -a blake2b_prox -o http://prox.ariabrain.com:3359 -u <TOKEN> --worker <WORKER>
```

<details>
<summary>PROX ariabrain nekominer</summary>

```json
{
  "name": "PROX ariabrain nekominer",
  "items": [{
    "coin": "PROX",
    "miner": "custom",
    "miner_config": {
      "url": "http://prox.ariabrain.com:3359",
      "miner": "nekominer-hiveos",
      "template": "%WAL%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a blake2b_prox --worker %WORKER_NAME%"
    }
  }]
}
```
</details>

```bash
# proximapool
./nekominer -a blake2b_prox -o stratum+tcp://proximapool.com:3355 -u <WORKER> -p <TOKEN>
```

<details>
<summary>PROX proximapool nekominer</summary>

```json
{
  "name": "PROX proximapool nekominer",
  "items": [{
    "coin": "PROX",
    "miner": "custom",
    "miner_config": {
      "url": "stratum+tcp://proximapool.com:3355",
      "miner": "nekominer-hiveos",
      "template": "%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a blake2b_prox -p <TOKEN>"
    }
  }]
}
```
</details>

```bash
# innovlab
./nekominer -a blake2b_prox -o stratum+ssl://global.innovlab.cc:19701 -u <ADDRESS> --worker <WORKER>

# innovlab (TCP)
./nekominer -a blake2b_prox -o stratum+tcp://eu3.innovlab.cc:19701 -u <ADDRESS> --worker <WORKER>
```

<details>
<summary>PROX innovlab nekominer</summary>

```json
{
  "name": "PROX innovlab nekominer",
  "items": [{
    "coin": "PROX",
    "miner": "custom",
    "miner_config": {
      "url": "stratum+ssl://global.innovlab.cc:19701",
      "miner": "nekominer-hiveos",
      "template": "%WAL%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a blake2b_prox --worker %WORKER_NAME%"
    }
  }]
}
```
</details>

```bash
# proximamine
./nekominer -a blake2b_prox -o stratum+ssl://pool.proximamine.com:3334 -u <ADDRESS>.<WORKER> -p <PASSWORD>
```

<details>
<summary>PROX proximamine nekominer</summary>

```json
{
  "name": "PROX proximamine nekominer",
  "items": [{
    "coin": "PROX",
    "miner": "custom",
    "miner_config": {
      "url": "stratum+ssl://pool.proximamine.com:3334",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a blake2b_prox -p <PASSWORD>"
    }
  }]
}
```
</details>

```bash
# suprnova
./nekominer -a blake2b_prox -o stratum+ssl://proxi.suprnova.cc:3356 -u <ADDRESS>.<WORKER> -p <TOKEN>
```

<details>
<summary>PROX suprnova nekominer</summary>

```json
{
  "name": "PROX suprnova nekominer",
  "items": [{
    "coin": "PROX",
    "miner": "custom",
    "miner_config": {
      "url": "stratum+ssl://proxi.suprnova.cc:3356",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a blake2b_prox -p <TOKEN>"
    }
  }]
}
```
</details>

## Pearl (PRL)

Dev fee: **0.5%**. Normal hashrate is currently achieved on Ampere GPUs. CPU load has been reduced, and Ampere and Ada performance has been improved.

```bash
./nekominer-pearl-sm86 -a pearl -u <ADDRESS>.<WORKER> -o stratum+ssl://moscow.pool.peryn.ai:3443
```

## Quantus (QTC)

```bash
# kryptex.network
./nekominer -a quantus -o ssl://qtc.kryptex.network:8049 -u <ADDRESS>.<WORKER>
```

<details>
<summary>QTC kryptex nekominer</summary>

```json
{
  "name": "QTC kryptex nekominer",
  "items": [{
    "coin": "QTC",
    "miner": "custom",
    "miner_config": {
      "url": "ssl://qtc.kryptex.network:8049",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a quantus"
    }
  }]
}
```
</details>

## Equihash (192,7) — Ycash (YEC)

```bash
# ninjaraider.com
./nekominer -a equihash192_7 -o ssl://ninjaraider.com:44561 -u <ADDRESS>.<WORKER>
```

<details>
<summary>YEC ninjaraider nekominer</summary>

```json
{
  "name": "YEC ninjaraider nekominer",
  "items": [{
    "coin": "YEC",
    "miner": "custom",
    "miner_config": {
      "url": "ssl://ninjaraider.com:44561",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a equihash192_7"
    }
  }]
}
```
</details>

## Equihash (144,5) — NULL

`-u` takes a `null1…` address.

```bash
# ninjaraider.com
./nekominer -a equihash144_5 -o ssl://ninjaraider.com:44981 -u <ADDRESS>.<WORKER>

# pool.ariabrain.com
./nekominer -a equihash144_5 -o 159.69.194.46:3353 -u <ADDRESS>.<WORKER>
```

<details>
<summary>NULL ninjaraider nekominer</summary>

```json
{
  "name": "NULL ninjaraider nekominer",
  "items": [{
    "coin": "NULL",
    "miner": "custom",
    "miner_config": {
      "url": "ssl://ninjaraider.com:44981",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a equihash144_5"
    }
  }]
}
```
</details>

## Exfer (EXFER)

Argon2id (m=64 MiB, t=2, p=1) memory-hard PoW.

```bash
# ninjaraider.com
./nekominer -a exfer -o ssl://ninjaraider.com:44913 -u <ADDRESS>.<WORKER>

# luckypool.io
./nekominer -a exfer -o ssl://exfer.luckypool.io:3336 -u <ADDRESS>.<WORKER>
```

| Pool | Connection |
|------|------------|
| ninjaraider.com | `ssl://ninjaraider.com:44913` or `ninjaraider.com:44912` |
| luckypool.io | `ssl://exfer.luckypool.io:3336` or `exfer.luckypool.io:3335` |

<details>
<summary>EXFER ninjaraider nekominer</summary>

```json
{
  "name": "EXFER ninjaraider nekominer",
  "items": [{
    "coin": "EXFER",
    "miner": "custom",
    "miner_config": {
      "url": "ssl://ninjaraider.com:44913",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a exfer"
    }
  }]
}
```
</details>

<details>
<summary>EXFER luckypool nekominer</summary>

```json
{
  "name": "EXFER luckypool nekominer",
  "items": [{
    "coin": "EXFER",
    "miner": "custom",
    "miner_config": {
      "url": "ssl://exfer.luckypool.io:3336",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a exfer"
    }
  }]
}
```
</details>

## Poscan — Numen (NUMN)

The miner includes a core optimized for a 405 MHz memory clock, with a small hashrate reduction. Set the memory clock with your system's overclocking tools, or pass `--lock-mclock 405`:

```bash
# ninjaraider.com
./nekominer -a poscan -o ssl://numen.ninjaraider.com:44961 -u <ADDRESS>.<WORKER> --lock-mclock 405
```

<details>
<summary>NUMN ninjaraider nekominer</summary>

```json
{
  "name": "NUMN ninjaraider nekominer",
  "items": [{
    "coin": "NUMN",
    "miner": "custom",
    "miner_config": {
      "url": "ssl://numen.ninjaraider.com:44961",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a poscan"
    }
  }]
}
```
</details>

## CMFD

On first start the miner downloads the model (~6.4 GB), so the first launch takes a while
and needs that much free disk space. `-u` takes the 64-hex payout address.

```bash
# pool.ariabrain.com
./nekominer -a cmfd -o "cmfd+tls://159.69.194.46:29445?pin=9dfb51083f287726117f689f87bc7a878792efcca58ca8b6f6e7c05ac5d152e9" -u <ADDRESS> --worker <WORKER>

# cmfd-pool.online
./nekominer -a cmfd -o "cmfd+tls://109.199.124.187:29465?pin=ebe88f5e05f3a222208d551d05b6d39057b64ce8239ba7a708d487e15ac711be" -u <ADDRESS> --worker <WORKER>
```

<details>
<summary>CMFD ariabrain nekominer</summary>

```json
{
  "name": "CMFD ariabrain nekominer",
  "items": [{
    "coin": "CMFD",
    "miner": "custom",
    "miner_config": {
      "url": "cmfd+tls://159.69.194.46:29445?pin=9dfb51083f287726117f689f87bc7a878792efcca58ca8b6f6e7c05ac5d152e9",
      "miner": "nekominer-hiveos",
      "template": "%WAL%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a cmfd --worker %WORKER_NAME%"
    }
  }]
}
```
</details>

<details>
<summary>CMFD cmfd-pool nekominer</summary>

```json
{
  "name": "CMFD cmfd-pool nekominer",
  "items": [{
    "coin": "CMFD",
    "miner": "custom",
    "miner_config": {
      "url": "cmfd+tls://109.199.124.187:29465?pin=ebe88f5e05f3a222208d551d05b6d39057b64ce8239ba7a708d487e15ac711be",
      "miner": "nekominer-hiveos",
      "template": "%WAL%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a cmfd --worker %WORKER_NAME%"
    }
  }]
}
```
</details>

## Vela (VELA)

On first start the miner downloads the model (~1.2 GB), so the first launch takes a while
and needs that much free disk space. `-u` takes a `vela1…` address.

```bash
# pool.ariabrain.com
./nekominer -a vela -o http://159.69.194.46:3349 -u <ADDRESS>.<WORKER>
```

<details>
<summary>VELA ariabrain nekominer</summary>

```json
{
  "name": "VELA ariabrain nekominer",
  "items": [{
    "coin": "VELA",
    "miner": "custom",
    "miner_config": {
      "url": "http://159.69.194.46:3349",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a vela"
    }
  }]
}
```
</details>

## BTX — btxv4

`btxv4` is the post-185'000 fork; **`btx` is an alias for it** — the pre-fork v3 PoW is gone.

`--pool-proto` defaults to `auto`, which probes the pool, so it can normally be omitted.
On every pool the worker goes after the address, `<ADDRESS>.<WORKER>`
(`--worker <WORKER>` does the same).

```bash
# ninjaraider.com
./nekominer -a btxv4 -o btxv4.ninjaraider.com:44950 -u <ADDRESS>.<WORKER>

# btx-pool.com
./nekominer -a btxv4 -o btx-pool.com:3334 -u <ADDRESS>.<WORKER>

# diffpool.xyz
./nekominer -a btxv4 -o btx.diffpool.xyz:3333 -u <ADDRESS>.<WORKER>
```

<details>
<summary>BTX ninjaraider nekominer</summary>

```json
{
  "name": "BTX ninjaraider nekominer",
  "items": [{
    "coin": "BTX",
    "miner": "custom",
    "miner_config": {
      "url": "btxv4.ninjaraider.com:44950",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a btxv4"
    }
  }]
}
```
</details>

<details>
<summary>BTX btx-pool nekominer</summary>

```json
{
  "name": "BTX btx-pool nekominer",
  "items": [{
    "coin": "BTX",
    "miner": "custom",
    "miner_config": {
      "url": "btx-pool.com:3334",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a btxv4"
    }
  }]
}
```
</details>

<details>
<summary>BTX diffpool nekominer</summary>

```json
{
  "name": "BTX diffpool nekominer",
  "items": [{
    "coin": "BTX",
    "miner": "custom",
    "miner_config": {
      "url": "btx.diffpool.xyz:3333",
      "miner": "nekominer-hiveos",
      "template": "%WAL%.%WORKER_NAME%",
      "install_url": "https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-hiveos-0.21.0.tar.gz",
      "user_config": "-a btxv4"
    }
  }]
}
```
</details>

## Downloads

See [Releases](../../releases).

- **os.dog package:** [`nekominer-osdog-0.21.0.tar.gz`](https://github.com/nr800/nekominer/releases/download/v0.21.0/nekominer-osdog-0.21.0.tar.gz)
