# argon2

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency implementation of [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html) Argon2id / Argon2i / Argon2d password hashing, key derivation, BLAKE2b (RFC 7693), and PHC string format encoding/verification.

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Features

- **Full RFC 9106 Argon2 (v0x13 / v19)**: supports `Argon2id` (recommended), `Argon2i`, and `Argon2d`, including configurable memory (`m`), iterations (`t`), parallelism (`p`), tag length, optional secret key (`K`), optional associated data (`X`), and multi-lane parallelism.
- **RFC 7693 BLAKE2b & `H'`**: variable output length (`1..64` bytes), keyed & unkeyed, incremental `Blake2bHasher`, plus RFC 9106 `Blake2bLong` (`H'`).
- **PHC String Format**: strict encode & decode (`$argon2id$v=19$m=...,t=...,p=...$<b64-salt-no-pad>$<b64-hash-no-pad>`), rejecting padding, invalid versions, out-of-order parameters, and non-canonical Base64.
- **Security Defaults**: OS CSPRNG salt generation via `std.rand.RandomBytes`, OWASP-recommended default `Params` (`m=19456` KiB, `t=2`, `p=1`, `tagLen=32`, `saltLen=16`), bounded parameter validation (rejects excessive `m`/`t`/`tagLen`/`saltLen`), best-effort zeroization of internal password/memory buffers, and constant-time digest comparison (`ConstantTimeEqual` / `ConstantTimeEqualSlices`).
- **Tested with Official Vectors**: verified against all 3 RFC 9106 Section 5 test vectors and RFC 7693 BLAKE2b vectors.
- **Performance**: register-minimal 4-variable `@NoGC` Argon2 & BLAKE2b quarter-round kernels with inline rotations, 4×-unrolled `core.simd.U32x4` block XOR & lane finalization, 8×-unrolled volatile `ZeroizeU64Ptr`, flat `.rodata` BLAKE2b sigma/Base64 tables, stack-allocated ping-pong buffers, and zero-alloc `*Into` APIs (`Blake2bInto`, `Blake2bLongInto`, `Blake2bHasher.FinalizeIntoSlice`, `HashRawInto`, `HashRawWithOptionsInto`).

## Installation

Add `argon2` to your `lin.toml`:

```toml
[dependencies]
"lin-community/argon2" = "0.1.9"
```

## Usage

### Password Hashing & Verification (PHC Format)

```lin
import argon2

fun Example() -> Unit ! argon2.Argon2Error {
	// Hash with OWASP-recommended Argon2id defaults and a fresh 16-byte OS CSPRNG salt
	let phc = try argon2.HashPassword("correct horse battery staple")

	// Verify in constant time
	let ok = try argon2.VerifyPassword("correct horse battery staple", phc)
	Println("verified: ${ok}")
}
```

### Custom Parameters & Raw Key Derivation

```lin
import argon2

fun DeriveExample() -> List[U8] ! argon2.Argon2Error {
	let params = argon2.Params.New(.Argon2id, 65536 as U32, 3 as U32, 4 as U32, 32 as U32)
	let salt = try argon2.GenerateSalt(16)
	let key = try argon2.DeriveKey(argon2.StringToBytes("master-passphrase"), salt, params)
	.Ok(key)
}
```

## Public API Overview

- **Types & Limits**: `Variant` (`Argon2d`, `Argon2i`, `Argon2id`), `Params`, `PhcHash`, `Argon2Error`, `Blake2bHasher`, `ARGON2_VERSION` (`19`), `MAX_MEMORY_KIB` (1 GiB), `MAX_ITERATIONS` (4096), `MAX_TAG_LEN` (1024), `MAX_SALT_LEN` (1024).
- **High-Level Password API**: `HashPassword`, `HashPasswordWithParams`, `HashPasswordWithSalt`, `VerifyPassword`, `GenerateSalt`.
- **Raw Hashing / KDF**: `HashRaw`, `HashRawInto`, `HashRawWithOptions`, `HashRawWithOptionsInto`, `DeriveKey`, `DeriveKeySlice`, `StringToBytes`, `ZeroizeBytes`, `ZeroizeSlice`.
- **PHC Format**: `EncodePHC`, `DecodePHC`, `PhcHash.Zeroize`.
- **Constant-Time Comparison**: `ConstantTimeEqual`, `ConstantTimeEqualSlices`.
- **BLAKE2b**: `Blake2b`, `Blake2bInto`, `Blake2bKeyed`, `Blake2bLong`, `Blake2bLongInto`, `Blake2bHasher` (`New`, `NewKeyed`, `Update`, `UpdateSlice`, `UpdateByte`, `UpdateU32LE`, `UpdateU64LE`, `Finalize`, `FinalizeIntoSlice`, `Zeroize`).

## Benchmarks

Measured on Apple Silicon (`aarch64-macos`) with `Lin 0.22.0-rc.1` (`lin bench --opt speed --samples 5 --time 300ms .`):

| Benchmark | `0.1.4` Baseline | `0.1.5` Optimized | Speedup | Allocs (`0.1.5`) |
| --- | ---: | ---: | ---: | ---: |
| `BenchArgon2id1024` (`m=1024, t=1, p=1`) | 3.9 ms (255.7 MB/s) | **413.3 us (2.36 GB/s)** | **9.44×** | 1.0 MB / 4 |
| `BenchArgon2i1024` (`m=1024, t=1, p=1`) | 3.9 ms (253.5 MB/s) | **412.8 us (2.37 GB/s)** | **9.45×** | 1.0 MB / 4 |
| `BenchArgon2idMultiLane` (`m=1024, t=1, p=2`) | 2.3 ms (440.2 MB/s) | **316.8 us (3.08 GB/s)** | **7.26×** | 1.0 MB / 24 |
| `BenchBlake2b1KB` | 9.9 us (99.0 MB/s) | **2.0 us (480.4 MB/s)** | **4.95×** | 80 B / 2 |
| `BenchBlake2bInto1KB` (zero-alloc) | 9.9 us *(vs `Blake2b`)* | **1.8 us (549.0 MB/s)** | **5.50×** | **0 B / 0** |
| `BenchBlake2bHasher1KB` (64B chunks) | 11.6 us (84.4 MB/s) | **2.3 us (425.0 MB/s)** | **5.04×** | 81 B / 2 |
| `BenchBlake2bLong1024` (`H'`, 1024B) | 33.5 us | **7.2 us** | **4.65×** | 1.0 KB / 2 |
| `BenchBlake2bLong1024Into` (zero-alloc) | 33.5 us *(vs `Blake2bLong`)* | **7.0 us (139.8 MB/s)** | **4.79×** | **0 B / 0** |

*Reference (`clang -O3` scalar C on the same machine, excluding 1 MiB volatile zeroization): Argon2 1024 KiB `t=1` `0.28 ms` (`3.52 GB/s`), BLAKE2b 1 KB `0.64 us` (`1.52 GB/s`).*

## Development

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
lin bench --opt speed --samples 5 --time 200ms .
```

## License

[Apache-2.0](LICENSE)
