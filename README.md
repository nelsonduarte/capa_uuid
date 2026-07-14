# capa_uuid

UUID generation and validation for Capa, with an **honest, minimal
capability surface**. Unlike the pure sibling libraries
([capa_base64](https://github.com/nelsonduarte/capa_base64),
[capa_hash](https://github.com/nelsonduarte/capa_hash)), this one *uses*
capabilities, and the whole point is that `capa --manifest` proves each
function asks for no more authority than its job needs:

| function | capability surface | why |
|----------|--------------------|-----|
| `uuid_v4`    | `{Random}`          | 16 random bytes |
| `uuid_v7_at` | `{Random}`          | random tail; caller supplies the timestamp |
| `uuid_v7`    | `{Random, Clock}`   | reads the wall clock, then delegates |
| `is_valid`   | *nothing* (pure)    | a structural check over characters |
| `version_of` | *nothing* (pure)    | reads one nibble |
| `nil_uuid`   | *nothing* (pure)    | a constant |

A function that never receives `Clock` **cannot** read the clock; one
that never receives `Random` **cannot** draw randomness. The type of
each function is the proof of its authority. There is no `Fs`, `Net`,
`Env`, `Db`, `Proc`, or `Unsafe` anywhere. Output is byte-identical on
the Python and Wasm backends for a fixed seed.

## Status

v0.1 (seed library). Scope, fixed by design:

- **Version 4** (RFC 4122 section 4.4): a random UUID. `uuid_v4`.
- **Version 7** (RFC 9562 section 5.7): a time-ordered UUID with a
  48-bit Unix-millisecond prefix. `uuid_v7` (wall clock) and
  `uuid_v7_at` (explicit timestamp, fully deterministic).
- **Validation**: `is_valid` (canonical lowercase check) and
  `version_of` (the version nibble, or a typed error).
- **The nil UUID**: `nil_uuid`.

Out of scope, by design:

- **Versions 1, 3, 5, 6, 8.** Not generated. (`is_valid` still accepts
  any well-formed canonical UUID regardless of version, and `version_of`
  reports versions 1..8.)
- **Parsing non-canonical forms** (uppercase, brace-wrapped GUIDs,
  `urn:uuid:` prefixes, no-dash hex). Rejected; normalise first.
- **A cryptographically secure RNG.** See the security note below.

## Quick start

```capa
import capa_uuid.uuid

fun main(stdio: Stdio, rand: Random, clock: Clock)
    // A random (version 4) UUID: needs only Random.
    stdio.println(uuid_v4(rand))

    // A time-ordered (version 7) UUID: needs Random and Clock.
    stdio.println(uuid_v7(rand, clock))

    // Validation and version extraction are pure (no capability).
    let id = "0193dc4d-8ccb-7234-bedc-ba9876543210"
    stdio.println("${is_valid(id)}")            // -> true
    match version_of(id)
        Ok(v)  -> stdio.println("version ${v}") // -> version 7
        Err(e) -> stdio.println(uuid_error_message(e))
```

The full runnable example is [`example.capa`](./example.capa); it prints
a v4 and a v7 UUID, validates them, and prints their versions.

```bash
capa --run example.capa
capa --wasm --run example.capa   # seeded values are byte-identical
```

## Install via capa.toml

```toml
[dependencies.capa_uuid]
git = "https://github.com/nelsonduarte/capa_uuid"
tag = "v0.1.0"
verify_key = "6C1D222D491FB88031E041A536CFB426101AA24B"
```

`capa install` runs `git verify-tag` against your GPG keyring; import
the publisher's key first (see [`SECURITY.md`](SECURITY.md) for the
fingerprint provenance and `gpg --import` instructions).

## API surface

From `capa_uuid.uuid`:

```capa
pub fun uuid_v4(rand: Random)                  -> String                    // random, needs {Random}
pub fun uuid_v7_at(rand: Random, unix_ms: Int) -> String                    // time-ordered, explicit ms, needs {Random}
pub fun uuid_v7(rand: Random, clock: Clock)    -> String                    // time-ordered, wall clock, needs {Random, Clock}
pub fun is_valid(s: String)                    -> Bool                      // pure
pub fun version_of(s: String)                  -> Result<Int, UuidError>    // pure
pub fun nil_uuid()                             -> String                    // pure

pub type UuidError =
    InvalidFormat(String)   // not a canonical 8-4-4-4-12 lowercase UUID
    InvalidVersion(Int)     // a canonical UUID whose version is not 1..8

pub fun uuid_error_message(e: UuidError) -> String
```

### Format and case

The canonical text form is 36 characters,

```
xxxxxxxx-xxxx-Mxxx-Nxxx-xxxxxxxxxxxx
```

32 lowercase hex digits in five dash-separated groups of 8-4-4-4-12,
where `M` is the version nibble and the top bits of `N` are the variant.

`is_valid` and `version_of` accept **only** this canonical **lowercase**
form (matching Python's `str(uuid.uuid4())` and the generators here). An
uppercase UUID, a brace-wrapped GUID (`{...}`), a `urn:uuid:` prefix, or
any trailing junk is **rejected**. Normalise with `String.to_lower()`
and strip braces first if you need to accept those.

`version_of` returns the version nibble for a valid UUID whose version
is `1..8`. The **nil UUID** is a valid canonical form but its version
nibble is `0`, so `version_of(nil_uuid())` is `Err(InvalidVersion(0))`,
not `Ok`.

### v7: `uuid_v7` vs `uuid_v7_at`

`uuid_v7(rand, clock)` reads `clock.now_secs()`, converts it to a 48-bit
millisecond timestamp, and calls `uuid_v7_at(rand, ms)`. The only reason
it holds `Clock` is to read the current time, and `Clock` is confined to
this one thin wrapper. `uuid_v7_at(rand, unix_ms)` takes the timestamp
explicitly, so it needs only `{Random}` and is fully deterministic for a
fixed seed and timestamp; use it for reproducible IDs, backdated
records, or testing.

**Timestamp range (caller's responsibility).** The 48-bit prefix stored
is `unix_ms mod 2^48`. `uuid_v7_at` does **not** validate `unix_ms`: a
value at or above `2^48` (`281474976710656`, roughly the year 10889) has
its high bits dropped, and a **negative** `unix_ms` wraps two's-
complement (for example `-1` yields an all-`f` prefix, `ffffffff-ffff`).
Either case still produces a well-formed, `is_valid` UUID with version
nibble `7`, but the encoded time is meaningless and no longer round-trips
to the input. The caller supplies the time, so passing an out-of-range or
negative `unix_ms` is a caller error, not a library one; there is no
error return for it. In-range values (`0 .. 2^48 - 1`) decode back to the
exact millisecond passed in.

## Implementation notes

`uuid_v4` draws 16 bytes from `Random.int_range(0, 256)`, then fixes
byte 6's high nibble to the version (`4`) and byte 8's top two bits to
the `10` variant. `uuid_v7_at` lays the 48-bit big-endian millisecond
timestamp into bytes 0..5, draws 10 random tail bytes, and stamps the
same version/variant nibbles (version `7`). Both render through one
formatter that emits 32 lowercase hex digits with the four dashes.

Capa lists are immutable-by-index, so the version/variant stamping
rebuilds the byte list rather than assigning `bytes[6] = ...`. Bitwise
operators bind looser than `+` in Capa, so every shifted term is
parenthesised, and each byte is masked with `& 0xFF`. The seeded RNG
(SplitMix64) and the formatting are shared across both backends, so a
seeded `uuid_v4` / `uuid_v7_at` is byte-identical on Python and Wasm.

## Verification

The suite was written **oracle-first** against Python's stdlib `uuid`
module, which is the oracle for **format and validation** (the random
*values* are Capa's seeded SplitMix64 output, not Python's, so those are
tested for **structure and determinism**, never oracled against Python's
value):

- **Validation table:** `is_valid` accepts `str(uuid.uuid4())`,
  `str(uuid.uuid1())`, an explicit version-6 value, two RFC 9562 v7
  strings, the all-`f` UUID, and the nil UUID; it rejects the empty
  string, wrong lengths, a non-hex character, uppercase, missing and
  misplaced dashes, a brace-wrapped GUID, a `urn:uuid:` prefix, and
  trailing whitespace.
- **`version_of`:** returns 4 / 1 / 6 / 7 for the corresponding vectors,
  `InvalidVersion(0)` for the nil UUID, and `InvalidFormat` for a
  malformed string.
- **v4 determinism + structure:** a fixed seed yields the same string
  every time and, because `capa test --both` diffs stdout, byte-
  identically on both backends; the pinned value is accepted by
  `is_valid`, has version nibble `4`, and a variant nibble in
  `{8, 9, a, b}`. Different seeds give different UUIDs.
- **v7 structure + timestamp:** version nibble `7`, variant `10xx`, and
  the 48-bit prefix decodes back to the *exact* `unix_ms` passed in (for
  `1734567890123`, `1`, and the 48-bit maximum `281474976710655`). Two
  v7s a known delta apart are ordered by their decoded prefix, and the
  live `uuid_v7` prefix tracks the wall clock.

```bash
capa test          # Python backend
capa test --both   # Python + Wasm, byte-identical stdout required
```

Current output of `capa test --both`:

```
capa test: 2 file(s) under .../capa_uuid/tests [backend: python+wasm]
test_generate.capa ... ok
test_validate.capa ... ok
2 test(s): 2 passed, 0 failed
```

`capa_test` is declared under `[dev-dependencies]` with the same
git + tag + verify_key shape as any published dependency, pinned to its
`v0.1.0` tag and verified against the publisher key, so `capa install`
runs the full three-layer check (lockfile SHA + GPG tag signature +
SLSA L2 provenance) on it. Dev-dependencies are resolved only when this
repository is the install root, so a consumer of `capa_uuid` never
fetches the test library.

## Audit claim

The whole reason this library exists alongside the pure ones is the
capability showcase. `capa --manifest uuid.capa` reports, per function:

```
uuid_v4      declared_capabilities: ["Random"]
uuid_v7_at   declared_capabilities: ["Random"]
uuid_v7      declared_capabilities: ["Random", "Clock"]
is_valid     declared_capabilities: []
version_of   declared_capabilities: []
nil_uuid     declared_capabilities: []
```

Every function additionally lists the capabilities it does **not** use
under `provably_excluded_capabilities`: `uuid_v4` provably excludes
`Clock`, `Db`, `Env`, `Fs`, `Net`, `Proc`, `Stdio`, and `Unsafe`;
`is_valid` / `version_of` / `nil_uuid` provably exclude **all** of
them, including `Random`. No function crosses `unsafe`. A program using
`capa_uuid` grants `uuid_v4` the authority to draw randomness and
nothing else, and grants the validators no authority at all, and the
compiler proves it.

## Honest posture

- **NOT cryptographically secure.** Capa's `Random` is SplitMix64, a
  fast, reproducible PRNG, **not** a CSPRNG. These UUIDs are fine for
  identifiers, keys, and time-ordering, but MUST NOT be used where a
  value's security depends on unpredictability (session tokens, API
  keys, password-reset nonces, CSRF tokens). Use a dedicated
  cryptographic source for those.
- **Verified, not audited.** Output is checked against the RFC formats
  and Python's `uuid` module for validation, on both backends. It has
  **not** been fuzzed or independently reviewed.
- **Canonical lowercase only.** The validators reject uppercase, braces,
  `urn:uuid:`, and no-dash forms by design; normalise before validating.

## License

MIT. See [`LICENSE`](./LICENSE). Release tags are GPG-signed; see
[`SECURITY.md`](./SECURITY.md) for the fingerprint and verification
instructions.
