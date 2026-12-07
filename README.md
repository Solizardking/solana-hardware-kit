# Solana Hardware Kit

The public home is [hardware.musebook.trade](https://hardware.musebook.trade).

This kit brings the **Muse Charm** and the **Muse Gadget SDK** to Solana.
The Muse Charm is the round-LCD gadget line the SDK targets: a small
240×240 device that shows a review surface and signs only after a physical
confirm. The Muse Gadget SDK is the ESP32-first starting point for building
those gadgets. These programs are the part you can run on a computer — they
do not flash a board, open a network connection, or read a provider key.

**Source:** synced from
[Solizardking/muse-gadget-sdk](https://github.com/Solizardking/muse-gadget-sdk)
branch `feat/solana-os-0.4.4` (head `303578f`). The host programs, examples,
and device trees are that branch's `solana/` tree at this repository's root;
[`pocket-wallet/`](pocket-wallet/README.md) and
[`firmware/`](firmware/solana-os/0.4.4/README.txt) come from the same
branch's repository root.

## Host programs

| Program | What it does |
|---|---|
| `hardware_wallet` | On-device wallet. Refuses to export the secret, shows the 240×240 review line, and signs only after a physical confirm. |
| `lcd_status` | Drives the 240×240 surface through home, review summary, expired, and cancelled. |
| `robotics_gate` | Applies `servo:15` only for a matching Solana confirmation. Mismatch, expiry, cancel, and a missing confirmation are refused. |
| `solana_os_check` | Checks the Solana OS 0.4.4 bundle in `firmware/solana-os/0.4.4` against `SHA256SUMS`. |
| `portfolio_preview` | Renders a fixed SOL/USDC quote preview. 10000000 lamports, 2500000 USDC base units, minimum out 980000. |

The offline 240×240 review page is [dashboard/index.html](dashboard/index.html).

## What's in the kit

- [`esp32/`](esp32/README.md) — the ESP32 Device SDK for the Muse Charm
  gadget family (round-LCD boards, simulators, signing components).
- [`linux/`](linux/README.md) — the Linux Device SDK.
- [`android/musegadgetstest`](android/musegadgetstest/README.md) and
  [`musegadgetstest`](musegadgetstest/README.md) — the Android and iOS phone
  test apps that stream video to a gadget display.
- [`pocket-wallet/`](pocket-wallet/README.md) — Pocket Wallet, the
  phone-approval gadget. Its physical press moves the screen to phone review
  and cannot sign or submit. The home lists every included surface: web,
  API, firmware, Linux companion, Cloudflare proxy, scripts, docs, CI, and
  the container files.
- [`firmware/solana-os/0.4.4`](firmware/solana-os/0.4.4/README.txt) — the
  prebuilt Solana OS 0.4.4 images for the BP26 badge. The same bundle is
  also kept at [`0.4.4/`](0.4.4/README.txt), as upstream keeps both.
  [`docs/solana-os.md`](docs/solana-os.md) is the flash note, and
  [`scripts/flash-solana-os.sh`](scripts/flash-solana-os.sh) flashes Solana
  OS 0.4.4 onto a BP26 badge after checking `SHA256SUMS`.
- [`web-flasher/`](web-flasher/README.md) — the browser installer:
  `index.html`, `boards.json`, `flasher-hooks.js`, `paced-serial.js`,
  `sdk-token.js`, and `make_manifest.py`.

## Build and run

From the repository root:

```sh
make test examples
./build/hardware_wallet
./build/robotics_gate
./build/solana_os_check
./build/lcd_status
./build/portfolio_preview
```

`make pocket-firmware` also runs the vendored Pocket Wallet confirmation
tests. The public demonstration seed is the 32-byte string
`solana-gadget-kit-hw-wallet-seed`. It is not a funded key. Ed25519 signatures
for that seed and the same payload match across runs.

Primary lines:

```text
WALLET signature=<128 hex chars> confirmed_verify=ok unconfirmed=refused
ROBOTICS match=applied mismatch=refused expired=refused cancelled=refused missing=refused
SOLANA_OS 0.4.4 checksums=ok files=4
PORTFOLIO sol=0.010000000 usdc=2.500000 quote_min_out=0.980000 venue=fixture
LCD frames=home,review,expired,cancelled size=240x240
```

The hardware-wallet signature is deterministic. A different payload does not
verify. The robotics actuator records `servo:15` only for command `arm.nudge`
while the confirmation is still inside its window.
