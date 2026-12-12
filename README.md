# lask-module-types

Refinement types for the values a [Lask](https://github.com/lask-task-runner/lask) task passes around: ports, hosts, `egress` entries, versions, digests, platforms, durations, and the names of Kubernetes and cloud objects.

```lask
import * as t from "types"

release(--version: t.VersionTag, --replicas: t.PositiveInt = 2, --region: t.AwsRegion = "ap-northeast-1"): String =
  "#{version}: #{replicas} replicas in #{region}"
```

`lask run release --version 1.0` is refused before anything runs, naming the argument and the type it is not:

```text
E-CLI-USAGE: the argument --version is "1.0", which is not a VersionTag (it does not satisfy '...')
```

Requires Lask 0.23.0 or later.

## Install

```text
lask deps add types --git https://github.com/lask-task-runner/lask-module-types --rev <rev>
```

## Proved and assumed

Each type comes in two modes (lask spec 4.7), with one predicate:

- **`t.Port`, proved** (`where`): `lask check` proves every value your program gives one. A literal is decided where it is written, a test narrows a value (`n >= 1 && n <= 65535 && is_integer(n) ? n : 8080`), and a type is known of a value of a narrower one (`DnsLabel` is a `DnsSubdomain`). A value from the command line is checked before the task starts, and one read from outside the program enters with `cast`, checked when it arrives. Take these for your own tasks.
- **`assumed.Port`, assumed** (`where!!`): nothing is asked of a caller that has not proven its value, `lask check` reports only a value that can never satisfy it (`W-REFINEMENT-REFUTED`), and the check at run time stays. Take these for a library's parameters, so a caller with a plain `String` is not made to prove it: [lask-module-tools](https://github.com/lask-task-runner/lask-module-tools) does.

```lask
import { assumed } from "types"

env(--egress: Array<assumed.Egress> | Null = null): Runnable = runnable(#alpine:3.22, egress = egress)
```

A predicate that decides a string by a pattern also refuses a newline: Lask matches a pattern line by line, so `^[0-9a-f]{64}$` alone would take `"\n"` followed by 64 digits.

## Catalog

| Group | Types |
|---|---|
| Numbers | `Positive` (> 0), `NonNegative` (≥ 0), `Natural` (whole, ≥ 0), `PositiveInt` (whole, ≥ 1), `Percent` (0–100), `Fraction` (0–1), `Port` (1–65535), `ExitStatus` (0–255) |
| Text | `NonEmpty`, `EnvVarName` (`AWS_REGION`), `PortString` (`"5432"`) |
| Networks | `Ipv4`, `Cidr4` (`10.0.0.0/8`), `Hostname` (RFC 1123), `Egress` (`registry.npmjs.org:443`, `*.github.com:443`, `[2001:db8::1]:443`), `HttpUrl`, `HttpsUrl`, `Email` |
| Files | `AccessMode` (`"rw"`, `"ro"`, `"none"`), `BaseAccess` (a mode, or a table of them), `RelativePath` (no `..`, not absolute) |
| Versions and digests | `Semver` (`1.4.2-rc.1`), `VersionTag` (`v1.4.2`), `Sha256`, `ImageDigest` (`sha256:…`), `GitSha` (40 digits), `ImageTag` |
| Platforms | `OciPlatform` (`linux/arm/v7`), `GoOs`, `GoArch`, `Duration` (`1h30m`, `250ms`) |
| Kubernetes | `DnsLabel` (a namespace, a service), `DnsSubdomain` (a ConfigMap, a Secret) |
| Clouds | `AwsRegion`, `AwsAccountId`, `GcpProjectId`, `GcpRegion` |

`Egress` takes what Lask takes in `egress`, and refuses what it refuses (the selftest checks both against the same entries); Lask still checks the parts of an IPv6 address when the command runs. `lask run <task> --help` shows each type with its predicate.

## What the prover does not yet follow

Lask 0.21.0 proves a crossing by comparisons, arithmetic of whole numbers, and patterns over values it knows; [test/proofs.lask](test/proofs.lask) holds what it proves of these types. It does not yet prove:

- a string built from a typed one into another pattern: `"v#{v}"` with `v: Semver` as a `VersionTag`, or `"#{host}:443"` as an `Egress`;
- a quotient: `p / 100` with `p: Percent` as a `Fraction`;
- the values of a table written out: `{ ".": "ro", "dist": "rw" }` as a proved `BaseAccess`. A mode alone is proven, and an assumed `BaseAccess` takes a table.

Where it does not, the value enters with `cast`, which is checked when it runs: `tag: t.VersionTag = cast("v#{v}")`.

## Testing

```text
lask check                                   # the module
lask eval --module test/selftest.lask all    # values each type takes and refuses, in both modes
lask check --module test/proofs.lask         # what the prover proves of them
sh scripts/assumed.sh --check                # lib/assumed.lask is generated from lib/proved.lask
```

## Layout

`lib/proved.lask` holds every type, and `main.lask` re-exports each by name; `lib/assumed.lask` is written from it by `scripts/assumed.sh`, never by hand, and re-exported as the namespace `assumed`. A new type goes in `lib/proved.lask` and the export list of `main.lask`, with a case in `test/selftest.lask` that gives it values to take and to refuse; then run `sh scripts/assumed.sh`.
