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
- **Performance**: allocation-free `@NoGC` Argon2/BLAKE2b kernels with single-pointer row/col rounds, unrolled pure-SSA compression, `.rodata` BLAKE2b sigma/Base64 tables, stack-allocated fixed buffers, single-reservation matrix allocation, and zero-copy `Slice[U8]` `H'` input.

## Installation

Add `argon2` to your `lin.toml`:

```toml
[dependencies]
"lin-community/argon2" = "0.1.3"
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
- **Raw Hashing / KDF**: `HashRaw`, `HashRawWithOptions`, `DeriveKey`, `StringToBytes`, `ZeroizeBytes`.
- **PHC Format**: `EncodePHC`, `DecodePHC`.
- **Constant-Time Comparison**: `ConstantTimeEqual`, `ConstantTimeEqualSlices`.
- **BLAKE2b**: `Blake2b`, `Blake2bKeyed`, `Blake2bLong`, `Blake2bHasher` (`New`, `NewKeyed`, `Update`, `UpdateSlice`, `UpdateByte`, `UpdateU32LE`, `UpdateU64LE`, `Finalize`).

## Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
