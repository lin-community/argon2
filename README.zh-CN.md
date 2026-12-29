# argon2

[English](README.md) | 简体中文

纯 Lin、零外部依赖实现的 [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html) Argon2id / Argon2i / Argon2d 密码哈希、密钥派生、BLAKE2b（RFC 7693）与 PHC 字符串格式编解码/校验库。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 特性

- **完整 RFC 9106 Argon2（v0x13 / v19）**：支持 `Argon2id`（推荐）、`Argon2i` 与 `Argon2d`，支持自定义内存（`m`）、迭代次数（`t`）、并行度（`p`）、输出长度以及可选密钥（`K`）和关联数据（`X`），并支持多 lane 并行计算。
- **RFC 7693 BLAKE2b 与 `H'`**：支持 `1..64` 字节可变输出长度、带密钥与无密钥模式、流式 `Blake2bHasher`，以及 RFC 9106 变长哈希函数 `Blake2bLong`（`H'`）。
- **PHC 字符串格式**：严格编解码 `$argon2id$v=19$m=...,t=...,p=...$<b64-salt-no-pad>$<b64-hash-no-pad>`，拒绝 `=` 填充、不支持的版本、乱序参数与非规范 Base64。
- **安全默认项**：使用 `std.rand.RandomBytes` 生成操作系统密码学安全随机盐，内置 OWASP 推荐默认参数（`m=19456` KiB、`t=2`、`p=1`、`tagLen=32`、`saltLen=16`），限制参数上限，尽力清零内部密码/内存缓冲区，并提供常量时间比较（`ConstantTimeEqual` / `ConstantTimeEqualSlices`）。
- **官方向量验证**：全部通过 RFC 9106 第 5 节 3 组官方测试向量与 RFC 7693 BLAKE2b 测试向量。
- **性能优化**：Argon2/BLAKE2b 热内核采用 `@NoGC` 无分配实现与单指针行列轮函数，BLAKE2b sigma 与 Base64 查表置于 `.rodata`，定长缓冲栈上分配，内存矩阵单次预留，`H'` 输入走零拷贝 `Slice[U8]`。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/argon2" = "0.1.3"
```

## 使用示例

### 密码哈希与校验（PHC 格式）

```lin
import argon2

fun Example() -> Unit ! argon2.Argon2Error {
	// 使用 OWASP 推荐的 Argon2id 默认参数与新的 16 字节 OS CSPRNG 随机盐
	let phc = try argon2.HashPassword("correct horse battery staple")

	// 常量时间校验
	let ok = try argon2.VerifyPassword("correct horse battery staple", phc)
	Println("verified: ${ok}")
}
```

### 自定义参数与原始密钥派生

```lin
import argon2

fun DeriveExample() -> List[U8] ! argon2.Argon2Error {
	let params = argon2.Params.New(.Argon2id, 65536 as U32, 3 as U32, 4 as U32, 32 as U32)
	let salt = try argon2.GenerateSalt(16)
	let key = try argon2.DeriveKey(argon2.StringToBytes("master-passphrase"), salt, params)
	.Ok(key)
}
```

## 公开 API 概览

- **类型与上限**：`Variant`（`Argon2d`、`Argon2i`、`Argon2id`）、`Params`、`PhcHash`、`Argon2Error`、`Blake2bHasher`、`ARGON2_VERSION`（`19`）、`MAX_MEMORY_KIB`（1 GiB）、`MAX_ITERATIONS`（4096）、`MAX_TAG_LEN`（1024）、`MAX_SALT_LEN`（1024）。
- **高层密码 API**：`HashPassword`、`HashPasswordWithParams`、`HashPasswordWithSalt`、`VerifyPassword`、`GenerateSalt`。
- **原始哈希 / KDF**：`HashRaw`、`HashRawWithOptions`、`DeriveKey`、`StringToBytes`、`ZeroizeBytes`。
- **PHC 格式**：`EncodePHC`、`DecodePHC`。
- **常量时间比较**：`ConstantTimeEqual`、`ConstantTimeEqualSlices`。
- **BLAKE2b**：`Blake2b`、`Blake2bKeyed`、`Blake2bLong`、`Blake2bHasher`（`New`、`NewKeyed`、`Update`、`UpdateSlice`、`UpdateByte`、`UpdateU32LE`、`UpdateU64LE`、`Finalize`）。

## 本地检查与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

[Apache-2.0](LICENSE)
