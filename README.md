# argon2

Pure-Lin, zero-dependency implementation of [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html) Argon2id / Argon2i / Argon2d password hashing, key derivation, BLAKE2b (RFC 7693), and PHC string format encoding/verification.

纯 Lin、零外部依赖实现的 [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html) Argon2id / Argon2i / Argon2d 密码哈希、密钥派生、BLAKE2b（RFC 7693）与 PHC 字符串格式编解码/校验库。

[English](#english) | [简体中文](#简体中文)

---

## English

### Features

- **Full RFC 9106 Argon2 (v0x13 / v19)**: supports `Argon2id` (recommended), `Argon2i`, and `Argon2d`, including configurable memory (`m`), iterations (`t`), parallelism (`p`), tag length, optional secret key (`K`), and optional associated data (`X`).
- **RFC 7693 BLAKE2b & `H'`**: variable output length (`1..64` bytes), keyed & unkeyed, incremental `Blake2bHasher`, plus RFC 9106 `Blake2bLong` (`H'`).
- **PHC String Format**: strict encode & decode (`$argon2id$v=19$m=...,t=...,p=...$<b64-salt-no-pad>$<b64-hash-no-pad>`), rejecting padding, invalid versions, out-of-order parameters, and non-canonical Base64.
- **Security Defaults**: OS CSPRNG salt generation via `std.rand.RandomBytes`, OWASP-recommended default `Params` (`m=19456` KiB, `t=2`, `p=1`, `tagLen=32`, `saltLen=16`), bounded parameter validation (rejects excessive `m`/`t`/`tagLen`/`saltLen`), best-effort zeroization of internal password/memory buffers, and constant-time digest comparison (`ConstantTimeEqual` / `ConstantTimeEqualSlices`).
- **Tested with Official Vectors**: verified against all 3 RFC 9106 Section 5 test vectors and RFC 7693 BLAKE2b vectors. Tested on Lin `0.20.2`.
- **Performance**: allocation-free `@NoGC` Argon2/BLAKE2b kernels, `.rodata` BLAKE2b sigma/Base64 tables, stack-allocated fixed buffers, single-reservation matrix allocation, and zero-copy `Slice[U8]` `H'` input.

### Installation

Add `argon2` to your `lin.toml`:

```toml
[dependencies]
argon2 = "0.1.2"
```

### Usage

#### Password Hashing & Verification (PHC Format)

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

#### Custom Parameters & Raw Key Derivation

```lin
import argon2

fun DeriveExample() -> List[U8] ! argon2.Argon2Error {
	let params = argon2.Params.New(.Argon2id, 65536 as U32, 3 as U32, 4 as U32, 32 as U32)
	let salt = try argon2.GenerateSalt(16)
	let key = try argon2.DeriveKey(argon2.StringToBytes("master-passphrase"), salt, params)
	.Ok(key)
}
```

### Public API Overview

- **Types & Limits**: `Variant` (`Argon2d`, `Argon2i`, `Argon2id`), `Params`, `PhcHash`, `Argon2Error`, `Blake2bHasher`, `ARGON2_VERSION` (`19`), `MAX_MEMORY_KIB` (1 GiB), `MAX_ITERATIONS` (4096), `MAX_TAG_LEN` (1024), `MAX_SALT_LEN` (1024).
- **High-Level Password API**: `HashPassword`, `HashPasswordWithParams`, `HashPasswordWithSalt`, `VerifyPassword`, `GenerateSalt`.
- **Raw Hashing / KDF**: `HashRaw`, `HashRawWithOptions`, `DeriveKey`, `StringToBytes`, `ZeroizeBytes`.
- **PHC Format**: `EncodePHC`, `DecodePHC`.
- **Constant-Time Comparison**: `ConstantTimeEqual`, `ConstantTimeEqualSlices`.
- **BLAKE2b**: `Blake2b`, `Blake2bKeyed`, `Blake2bLong`, `Blake2bHasher` (`New`, `NewKeyed`, `Update`, `UpdateSlice`, `UpdateByte`, `UpdateU32LE`, `UpdateU64LE`, `Finalize`).

### Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
```

---

## 简体中文

### 特性

- **完整 RFC 9106 Argon2（v0x13 / v19）**：支持 `Argon2id`（推荐）、`Argon2i` 与 `Argon2d`，支持自定义内存（`m`）、迭代次数（`t`）、并行度（`p`）、输出长度以及可选密钥（`K`）和关联数据（`X`）。
- **RFC 7693 BLAKE2b 与 `H'`**：支持 `1..64` 字节可变输出长度、带密钥与无密钥模式、流式 `Blake2bHasher`，以及 RFC 9106 变长哈希函数 `Blake2bLong`（`H'`）。
- **PHC 字符串格式**：严格编解码 `$argon2id$v=19$m=...,t=...,p=...$<b64-salt-no-pad>$<b64-hash-no-pad>`，拒绝 `=` 填充、不支持的版本、乱序参数与非规范 Base64。
- **安全默认项**：使用 `std.rand.RandomBytes` 生成操作系统密码学安全随机盐，内置 OWASP 推荐默认参数（`m=19456` KiB, `t=2`, `p=1`, `tagLen=32`, `saltLen=16`），并提供常量时间比较（`ConstantTimeEqual` / `ConstantTimeEqualSlices`）。
- **官方向量验证**：全部通过 RFC 9106 第 5 节 3 组官方测试向量与 RFC 7693 BLAKE2b 测试向量，已在 Lin `0.20.2` 验证通过。
- **性能优化**：Argon2/BLAKE2b 热内核采用 `@NoGC` 无分配实现，BLAKE2b sigma 与 Base64 查表置于 `.rodata`，定长缓冲栈上分配，内存矩阵单次预留，`H'` 输入走零拷贝 `Slice[U8]`。

### 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
argon2 = "0.1.2"
```

### 使用示例

```lin
import argon2

fun Example() -> Unit ! argon2.Argon2Error {
	let phc = try argon2.HashPassword("correct horse battery staple")
	let ok = try argon2.VerifyPassword("correct horse battery staple", phc)
	Println("verified: ${ok}")
}
```

### 本地检查与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
