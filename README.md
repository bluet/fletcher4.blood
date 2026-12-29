# fletcher4.blood (`bluet.fletcher4`)

[![BloodPkg](https://bloodpkg.org/badge/bluet/fletcher4.blood.svg)](https://bloodpkg.org/pkg/bluet/fletcher4.blood/)

High-performance, **zero-`unsafe`**, **zero-capability (`caps: []`)**, **zero-FFI** ZFS/OpenZFS Fletcher-4 checksum library for the [Blood](https://blood-lang.org/) programming language — reaching **35.1 GB/s** on AVX-512 using `std.simd.u64x8`.

Built for storage and backup integrity pipelines (originating from [BunkerVault](https://bunkervault.io/) / VORC).

## Requirements

- **Blood `>= v0.0.26`** (or `anomalyco/blood` `dev` branch **>= commit `78b55f41`**, which includes PR [`#9292`](https://github.com/anomalyco/blood/pull/9292) exposing `std.simd.u64x4` and `std.simd.u64x8`).
- Clang 16+ & `lld` for native builds (`blood test --engine vm` works without Clang).

## Features

- **Zero `unsafe`, Zero C, Zero FFI, Zero Host Capabilities (`caps: []`)**: Safe to add to any Blood project with zero capability grants.
- **8-Lane (`u64x8`) & 4-Lane (`u64x4`) SIMD**: Exact OpenZFS lane-folding formulas (`zfs_fletcher_avx512.c`, `zfs_fletcher_superscalar4.c`). Under `BLOOD_CPU=native` on AVX-512 CPUs, LLVM lowers the hot loop directly to 5 vector instructions (`vpmovzxdq mem->zmm` + 4× `vpaddq zmm`) with zero bounds checks and zero stack spills.
- **Safe Zero-Padding by Default (`sum_safe`)**: Includes all trailing 1–3 bytes when input length is not 4-byte aligned, avoiding OpenZFS `fletcher_4_native_varsize()` silent trailing-byte truncation (tracked in [openzfs/zfs#16910](https://github.com/openzfs/zfs/issues/16910)).
- **OpenZFS-Compatible Mode (`sum_openzfs_compat`)**: Bit-identical to OpenZFS `fletcher_4_native_varsize()`.
- **Algebraic Block Combine (`combine`)**: Exact OpenZFS `zstream` combine guarded by a Blood `requires` contract (`chunk_bytes % 4 == 0 && chunk_bytes <= 4 MiB`) so 64-bit coefficients never overflow.
- **Streaming Incremental `Hasher`**: Proper 4-byte carry-over across arbitrary unaligned chunk boundaries, 4 MiB bounded SIMD combine, and non-mutating `hasher_finalize_safe()` / `hasher_finalize_openzfs()`.

## Installation

Add to your `package.blood` via `blood pkg`:

```sh
blood pkg add github:bluet/fletcher4.blood@v0.1.0
```

Or declare directly in `package.blood`:

```blood
Dep {
    name: "bluet.fletcher4",
    source: .Git { url: "https://github.com/bluet/fletcher4.blood.git", tag: "v0.1.0" },
    caps: [],
}
```

## Quick Start

```blood
namespace example

pub fn demo() {
    let data = std.bytes.of_str("hello world") // 11 bytes (non-4B-aligned)

    // Recommended: safe zero-padded SIMD checksum (covers all 11 bytes)
    let safe = bluet.fletcher4.sum_safe(data)
    let hex = bluet.fletcher4.to_hex(safe)
    // "00000000dc47f249000000022497dd8800000003d9542e2f00000005fa7ce43e"

    // OpenZFS varsize-compatible (ignores last 3 bytes, per OpenZFS #16910)
    let compat = bluet.fletcher4.sum_openzfs_compat(data)
    // "00000000dbe385d700000001484feb3f00000001b4bc50a7000000022128b60f"

    // Incremental streaming across arbitrary chunk boundaries
    let h = bluet.fletcher4.hasher_new()
    bluet.fletcher4.hasher_update(mut h, std.bytes.of_str("hello "))
    bluet.fletcher4.hasher_update(mut h, std.bytes.of_str("world"))
    let streamed = bluet.fletcher4.hasher_finalize_safe(h)
    assert streamed == safe
}
```

## API Summary

| Symbol | Signature |
|---|---|
| `Checksum` | `@derive(Copy, Eq) pub struct Checksum { pub a: u64, pub b: u64, pub c: u64, pub d: u64 }` |
| `sum_safe` | `pub fn sum_safe(data: [u8]) -> Checksum` (8-lane `u64x8`, safe zero-padding) |
| `sum_safe_u64x4` | `pub fn sum_safe_u64x4(data: [u8]) -> Checksum` (4-lane `u64x4`, AVX2 / NEON) |
| `sum_safe_scalar` | `pub fn sum_safe_scalar(data: [u8]) -> Checksum` (portable scalar reference) |
| `sum_openzfs_compat` | `pub fn sum_openzfs_compat(data: [u8]) -> Checksum` (OpenZFS varsize behavior) |
| `combine` | `pub fn combine(prev: Checksum, chunk_bytes: u64, chunk_sum: Checksum) -> Checksum requires chunk_bytes % 4u64 == 0u64 && chunk_bytes <= 4194304u64` |
| `to_hex` | `pub fn to_hex(cs: Checksum) -> str` (64-char lowercase hex) |
| `Hasher` | `hasher_new()`, `hasher_update(mut h, [u8])`, `hasher_finalize_safe(h)`, `hasher_finalize_openzfs(h)`, `hasher_reset(mut h)` |

## Benchmarks

**Environment**: Intel Xeon W-2245 @ 3.90 GHz (AVX-512), Linux x86-64, Blood `0.0.26` (`#78b55f41`), `BLOOD_CPU=native --release --opt 3 --lto thin`, verified with `@inline(never)` + `.black_box()` (zero DCE).

| Buffer Size | **Blood `u64x8` (AVX-512)** | Blood `u64x4` (AVX2) | Blood Scalar | Go PureGo | Go Scalar Asm | `go-simd` Hand-Asm AVX-512 |
|---|---:|---:|---:|---:|---:|---:|
| **16 KiB (L1)** | **35.12 GB/s** | 23.61 GB/s | 7.04 GB/s | 3.88 GB/s | 9.76 GB/s | 24.20 GB/s |
| **128 KiB (L2)** | **29.83 GB/s** | 20.99 GB/s | 7.05 GB/s | 2.74 GB/s | 9.82 GB/s | 34.61 GB/s |
| **256 KiB (L2)** | **30.80 GB/s** | 22.62 GB/s | 7.10 GB/s | 3.90 GB/s | 9.86 GB/s | 35.95 GB/s |
| **1 MiB** | **26.78 GB/s** | 19.85 GB/s | 6.88 GB/s | 3.43 GB/s | 9.91 GB/s | 33.43 GB/s |
| **16 MiB (L3)** | **14.52 GB/s** | 13.87 GB/s | 6.47 GB/s | 3.75 GB/s | 8.23 GB/s | 16.29 GB/s |
| **128 MiB (RAM)** | **11.73–12.06 GB/s** | 10.96–11.24 GB/s | 6.21–6.31 GB/s | 3.83 GB/s | 7.59 GB/s | 12.23 GB/s |

### ARM64 Benchmarks (AWS Graviton4 `c8g.medium`, Neoverse-V2, 1 core, Official Blood `v0.0.26`)

| Buffer Size | **Blood `u64x8` (0 `unsafe`)** | Blood `u64x4` | Blood Scalar | Go `go-simd/fletcher4` (Hand-Asm NEON) | Blood vs Go NEON |
|---|---:|---:|---:|---:|---:|
| **16 KiB (L1)** | **15.65 GB/s** | 13.44 GB/s | 5.28 GB/s | 10.75 GB/s | **+45.6% faster** |
| **128 KiB (L2)** | **16.09 GB/s** | 13.49 GB/s | 5.29 GB/s | 10.88 GB/s | **+47.9% faster** |
| **256 KiB (L2)** | **16.08 GB/s** | 13.31 GB/s | 5.27 GB/s | 10.67 GB/s | **+50.7% faster** |
| **1 MiB (L2)** | **15.82 GB/s** | 13.24 GB/s | 5.27 GB/s | 10.44 GB/s | **+51.5% faster** |
| **16 MiB (L3)** | **13.40 GB/s** | 11.94 GB/s | 5.28 GB/s | 10.31 GB/s | **+30.0% faster** |
| **128 MiB (RAM)** | **13.51 GB/s** | 11.38 GB/s | 5.28 GB/s | 10.43 GB/s | **+29.5% faster** |

Generated AVX-512 hot loop (`objdump -d` on `sum_u64x8_aligned`):

```asm
vpmovzxdq (%rsi,%rax,1),%zmm3
vpaddq    %zmm3,%zmm4,%zmm4
vpaddq    %zmm2,%zmm4,%zmm2
vpaddq    %zmm0,%zmm2,%zmm0
vpaddq    %zmm1,%zmm0,%zmm1
```

## Running Tests & Benchmarks

```sh
# Library check & tests (zero host capabilities)
blood load .
blood check
blood test

# Standalone benchmark package (kept separate so the library stays caps: [])
cd bench
blood load .
BLOOD_CPU=native blood build --release --opt 3 --lto thin -o ./fletcher4_bench
./fletcher4_bench
```

## License

MIT License — see [LICENSE](LICENSE).
