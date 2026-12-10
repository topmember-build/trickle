<p align="center">
  <img src="assets/banner.png" alt="Trickle: pay over time, on-chain" width="100%">
</p>

<p align="center">
  <a href="https://youtu.be/Nn6nUdBBWys"><img alt="Demo video" src="https://img.shields.io/badge/demo-watch%20on%20YouTube-ff0033?logo=youtube&logoColor=white"></a>
  <a href="https://onyx.testnets.gno.land/r/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/trickle3"><img alt="Live on Onyx testnet" src="https://img.shields.io/badge/live-Onyx%20testnet-7c9cff"></a>
  <img alt="Built on Gno.land" src="https://img.shields.io/badge/built%20on-Gno.land-2dd4bf">
  <img alt="19 tests passing" src="https://img.shields.io/badge/tests-19%20passing-2dd4bf">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-lightgrey"></a>
</p>

**Pay over time, on-chain.** Trickle is a streaming and vesting payments realm built on Gno.land and deployed to the Gno.land Onyx testnet. A sender locks GNOT for a recipient. The funds unlock block by block, the recipient claims whatever has unlocked, and the sender can cancel to take back the part that has not.

Use it for payroll, grants, contractor milestones, or team vesting, without trusting anyone to remember to pay.

> Submission for the Gnome Tavern Hackathon. Trickle is an independent project and is not affiliated with or endorsed by Gno.land.

## Demo

<p align="center">
  <a href="https://youtu.be/Nn6nUdBBWys">
    <img src="assets/demo-thumbnail.png" alt="Watch the 95-second Trickle demo on YouTube" width="720">
  </a>
</p>

A 95-second walkthrough on the live testnet deployment: create a stream, watch it unlock, claim, cancel, and the test run. [Watch it on YouTube](https://youtu.be/Nn6nUdBBWys).

## Quick links

| | |
|---|---|
| Live dashboard | [onyx.testnets.gno.land/r/.../trickle3](https://onyx.testnets.gno.land/r/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/trickle3) |
| Demo video | [youtu.be/Nn6nUdBBWys](https://youtu.be/Nn6nUdBBWys) |
| Stream realm | `gno.land/r/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/trickle3` |
| Vesting package | `gno.land/p/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/vesting` |
| Network | Onyx testnet, chain ID `onyx-1` |

## Life of a stream

```mermaid
flowchart LR
    A["Sender creates a stream<br/>and locks GNOT"] --> B{"Cliff reached?"}
    B -- no --> C["Nothing unlocked yet"]
    C --> B
    B -- yes --> D["Funds unlock<br/>every block"]
    D --> E["Recipient claims<br/>what has unlocked"]
    D --> F["Sender cancels"]
    F --> G["Recipient keeps the unlocked part<br/>Sender gets the rest back"]
```

## Live deployment (Onyx testnet, chain ID `onyx-1`)

| Piece | Path |
|---|---|
| Stream realm | `gno.land/r/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/trickle3` |
| Vesting math package | `gno.land/p/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/vesting` |

Deployment transaction of the vesting package on `onyx-1`: `GiRxssYg5pDetnawfBNw+YKOBLlQjcNp+kF5lUld3qc=`

Read the live dashboard straight from the Onyx RPC (no wallet needed):

```
gnokey query vm/qrender -data "gno.land/r/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/trickle3:" -remote https://rpc.onyx.testnets.gno.land:443
```

The home page lists streams with status badges and progress bars, and each stream page (`...trickle3:stream/1`) shows the exact commands to claim or cancel it.

Open the live dashboard in your browser: <https://onyx.testnets.gno.land/r/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/trickle3>

> Earlier builds of the same realm are at `.../trickle` and `.../trickle2`. Deployed Gno packages are permanent, so each dashboard improvement went to a new path. The money logic is identical in all three, and `trickle3` is the current one.

## How it works

1. **Create:** the sender calls `CreateStream(recipient, cliffBlocks, durationBlocks)` and attaches GNOT. The funds are held by the realm.
2. **Unlock:** nothing unlocks until the cliff has passed. After that, funds unlock linearly per block until the stream ends.
3. **Claim:** only the recipient can call `Claim(id)`. It pays out everything unlocked and not yet claimed.
4. **Cancel:** only the sender can call `Cancel(id)`. The recipient receives what has unlocked and not been claimed, and the sender receives the rest. Nothing is created or lost.

Time is measured in **block height**, so behaviour is deterministic and easy to test.

## Realm API

| Function | Who | What |
|---|---|---|
| `CreateStream(recipient, cliffBlocks, durationBlocks) int64` | any user, with GNOT attached | creates a stream, returns its id |
| `Claim(id) int64` | recipient | pays unlocked funds, returns the amount |
| `Cancel(id) int64` | sender | splits funds, returns the sender's refund |
| `Count() int64` | anyone | number of streams |
| `Vested(id) int64` | anyone | amount unlocked so far, in ugnot |
| `Claimable(id) int64` | anyone | amount the recipient can claim now |
| `Render(path)` | anyone | the gnoweb dashboard |

Other realms can import the realm's read-only functions, and any Gno project can import the vesting package below.

## The vesting package (`p/vesting`)

A small, pure, importable package with no dependencies. It holds the unlock math:

- `NewSchedule(total, start, cliff, duration)` validates a schedule.
- `Vested(height)`, `Claimable(height, claimed)` and `Split(height, claimed)` give exact amounts.
- Integer-only arithmetic. The total is split as `q*duration + r`, so large amounts cannot overflow and rounding never loses a unit.
- `Split` always satisfies `claimed + toRecipient + toSender == Total`.

## Design notes

- **Checks, then effects, then payment:** state is updated before any coins leave the realm.
- **Caller checks:** the realm verifies the caller is the current realm context and that `CreateStream` is called directly by a user.
- **Exact deposits:** exactly one positive `ugnot` coin must be attached, so a stream can never be under-funded.
- **No admin keys:** there is no owner and no way for anyone to withdraw another stream's funds.

## Testing

- `p/vesting`: 10 tests (validation, linear unlock, cliff edges, rounding, very large amounts, monotonic and bounded unlock, claimable, fund conservation, cancel before the cliff).
- `r/trickle3`: 9 tests (create and input rejection, claim rules, exact claim amounts, cancel split, cancel after a partial claim, cancel before the cliff, cancel on a finished stream, dashboard rendering). Rejections are checked with `revive`, so each one must really abort.

Run them with `gno test -v .` in each package folder.

**Verified live on onyx-1:** a claim 41 blocks into a 10 GNOT, 100-block stream paid exactly 4.1 GNOT. A cancel 15 blocks into a 10 GNOT, 1000-block stream paid 0.15 GNOT to the recipient and refunded 9.85 GNOT to the sender, which sums to exactly 10. A claim by the sender was rejected with "only the recipient can claim".

## Try it yourself

Create a stream (5 GNOT, no cliff, 2000 blocks):

```
gnokey maketx call -pkgpath "gno.land/r/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/trickle3" -func CreateStream -args <recipient-address> -args 0 -args 2000 -send 5000000ugnot -gas-fee 1000000ugnot -gas-wanted 20000000 -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>
```

Read the dashboard:

```
gnokey query vm/qrender -data "gno.land/r/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/trickle3:stream/1" -remote https://rpc.onyx.testnets.gno.land:443
```

Claim as the recipient:

```
gnokey maketx call -pkgpath "gno.land/r/g1t44400xxdq5a4w4mf7z95jl2qwretpetnvrng4/trickle3" -func Claim -args 1 -gas-fee 1000000ugnot -gas-wanted 20000000 -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <recipient-key>
```

Get test GNOT from faucet.gno.land.

## Project layout

```
p/vesting/    pure unlock math + tests
r/trickle/    first deployment (same logic, plain dashboard)
r/trickle2/   second deployment (progress bars and badges)
r/trickle3/   current realm + tests (explanatory dashboard)
assets/       logo, banner and demo thumbnail
gnowork.toml  lets Gno tools resolve the local packages
```

## Roadmap

- Streams that can be created by other realms, so projects can vest tokens through Trickle.
- GRC20 token streams alongside GNOT.
- A web frontend with wallet support.

## License

MIT, see [LICENSE](LICENSE).
