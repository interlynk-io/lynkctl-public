# lynkctl

**Firmware SBOMs from build evidence.**

lynkctl works from your build artifacts and produces a CycloneDX 1.6 SBOM of what went into the firmware image: vendor SDKs, RTOS, vendored open source, and the compiler's own runtime libraries. The same binary also covers application ecosystems such as npm, Python, Go, Rust, Java, and .NET.

[Request access](mailto:support@interlynk.io?subject=lynkctl%20access) · [Embedded C/C++ solution](https://www.interlynk.io/solutions/embedded-cpp) · [Supported toolchains](#supported-toolchains) · [Example SBOMs](examples/sboms/README.md) · [Documentation](#documentation)

> lynkctl is proprietary software from [Interlynk](https://interlynk.io). This repository holds its public documentation, example SBOMs, and CI templates. Current release: **v0.4.4**.

## Why embedded teams use lynkctl

- **It follows the build, not just the source tree.** The SBOM reflects what was linked into the image. Code that is present but never linked is marked excluded, or dropped with `--exclude-unused`.
- **It finds what source scanners miss.** Toolchain runtimes (newlib-nano, IAR DLib, TI RTS), vendor SDK packages, and open source copied into your tree are identified with versions, Package URLs, and licenses.
- **It needs no IDE or license server.** IAR Embedded Workbench, Keil µVision, and TI Code Composer Studio projects work without the IDE or compiler installed, so a plain Linux CI runner works.
- **It is ready for CI and regulation.** Reproducible output, `--strict` gating, firmware image hashes, CPE identifiers, and built-in BSI TR-03183-2 checks.
- **It works offline.** No network access is needed during generation, so air-gapped builds are supported.

## Same firmware, three toolchains

One STM32L452 application, built three ways and scanned with lynkctl v0.4.4. The SDK and middleware are identical across builds; the runtime libraries change with the compiler, and lynkctl reports exactly that.

| Component | GNU Make + GCC | CMake + GCC | GNU Make + IAR |
| --- | --- | --- | --- |
| STM32CubeL4 | v1.18.2 | v1.18.2 | v1.18.2 |
| cmsis_device_l4 | v1.7.5 | v1.7.5 | v1.7.5 |
| CMSIS 5 / CMSIS-DSP | 5.6.0 | 5.6.0 | 5.6.0 |
| Compiler runtime | gcc 13.2.1, newlib-nano | gcc 13.2.1, newlib-nano | IAR DLib, ARM Runtime, Math 10.10.2 |
| Vendored open source | libcrc | libcrc | — (not in this variant) |
| Firmware image hash | — (no image in fixture) | SHA-256 + SHA-512 | SHA-256 + SHA-512 |

Every SBOM, the exact command, and the full diagnostics are in [examples/sboms](examples/sboms/README.md), along with a TI Code Composer Studio example for the TM4C123.

## Supported toolchains

| Build system | Compilers | Linkers | Status |
| --- | --- | --- | --- |
| **GNU Make** | GCC/Clang cross toolchains (e.g. `arm-none-eabi-gcc`), IAR `iccarm`, Keil `armcc`/`armclang` | GNU ld, IAR ILINK, Arm `armlink` | Supported |
| **CMake** | GCC, Clang, IAR | GNU ld, IAR ILINK | Supported |
| **IAR Embedded Workbench for Arm** | `iccarm` | IAR ILINK (`ilinkarm`) | Supported |
| **Keil µVision** | Arm Compiler 5 (`armcc`), Arm Compiler 6 (`armclang`) | Arm `armlink` | Supported |
| **TI Code Composer Studio** | TI Arm `armcl`, MSP430 `cl430` | TI `armlnk`, `lnk430` | Validated configurations¹ |

¹ Validated with CCS 12.8.1: TI Arm 20.2.7.LTS on TM4C123GH6PM and TM4C1294NCPDT, and MSP430 21.6.1.LTS on MSP430G2553. [Ask us](mailto:support@interlynk.io) about other CCS configurations.

lynkctl runs on Linux (x86_64, arm64), macOS (Apple silicon, Intel), Windows x64, and WSL2. It writes CycloneDX 1.6 JSON with Package URLs, licenses, CPEs where verified, and SHA-256/SHA-512 hashes of the shipped firmware image. Reproducible output, `--strict` CI gating, and BSI TR-03183-2 checks are built in.

## MCU families and SDKs

| Vendor | Devices | SDKs and libraries recognized |
| --- | --- | --- |
| **STMicroelectronics** | STM32 | STM32Cube HAL/LL, CMSIS device packs, BSP, USB Device/Host middleware, STM32 Cryptographic Library, STM32CubeMX `.ioc` |
| **NXP** | Kinetis, LPC, i.MX RT, MCX, S32K | MCUXpresso SDK, Kinetis SDK 1.x/2.x, MQX, Processor Expert |
| **Texas Instruments** | TM4C, MSP430, CC13xx/CC26xx/CC32xx | TivaWare, driverlib, TI compiler runtime libraries |
| **Nordic Semiconductor** | nRF51, nRF52, nRF53, nRF54, nRF70, nRF91 | Device identification |
| **Infineon** | XMC, AURIX, PSoC 4/6, TRAVEO T2G | Device identification |
| **Arm** | Cortex-M | CMSIS Core, CMSIS-DSP, CMSIS-RTOS2 |

**RTOS and frameworks:** FreeRTOS (kernel version detected), RIOT OS, MQX.
**Vendored open source:** code copied into your tree is identified with its upstream project and version, for example TinyCrypt, FatFs, kissfft, micro-ecc, umm_malloc, and libcrc.

## Beyond firmware

The same `lynkctl generate` covers the application side of your product:

| Ecosystem | Inputs |
| --- | --- |
| JavaScript | npm, Yarn, pnpm, Bun lockfiles |
| Python | requirements, pyproject, Poetry, Pipenv, PDM, uv |
| Go | `go.mod`/`go.sum`, with module licenses and hashes |
| Rust | Cargo |
| Java/JVM | Maven, Gradle |
| .NET | NuGet project files and lockfiles, `packages.config`, Paket, `deps.json` |
| Ruby, PHP, Lua, Gleam | Bundler, Composer, installed LuaRocks trees, Gleam |
| Built artifacts | wheels, Conda packages, JARs/WARs, VSIX, Electron `asar`, Go binaries, `cargo auditable` Rust binaries, .NET assemblies |
| CI | GitHub Actions workflow dependencies |

## How it fits your pipeline

```mermaid
flowchart LR
    A["Your project"] --> L[lynkctl generate]
    B["Build output<br/>linker map · firmware image"] --> L
    L --> S["CycloneDX 1.6 SBOM<br/>versions · PURLs · licenses · CPEs"]
    L --> D["Diagnostics<br/>(fail CI with --strict)"]
```

## Get started

[Contact Interlynk](mailto:support@interlynk.io?subject=lynkctl%20access) for a binary and license, or read more about [Interlynk for embedded C/C++](https://www.interlynk.io/solutions/embedded-cpp). Then:

```sh
lynkctl version --json

# Auto-detect the build system
lynkctl generate ./firmware --evidence -o firmware.cdx.json

# IAR project, one configuration, with the shipped image hashed
lynkctl generate ./firmware.ewp --iar-config Release \
  --distribution-file ./Release/Exe/firmware.bin --evidence -o firmware.cdx.json
```

The SBOM goes to stdout or `-o`; diagnostics go to stderr. Add `--strict` to fail CI on warnings.

## Documentation

- [Installation and access](docs/installation.md)
- [Firmware generation guide](docs/usage.md)
- [Diagnostics and reproducibility](docs/diagnostics.md)
- [Example SBOMs](examples/sboms/README.md)
- [CI integration examples](examples/ci/README.md)
- [Benchmark methodology](benchmark/README.md)
- [Interlynk for embedded C/C++](https://www.interlynk.io/solutions/embedded-cpp)
- [Interlynk platform documentation](https://docs.interlynk.io/)

## Output format

lynkctl writes **CycloneDX 1.6 JSON**, with SPDX license expressions for component licenses. **SPDX 3.0.1** output is in development. `lynkctl upload` sends CycloneDX or SPDX JSON SBOMs to the Interlynk platform.

## Questions and contributions

Use [issues](https://github.com/interlynk-io/lynkctl-public/issues) for public documentation questions and reproducible examples. Send private projects and licensing requests to [support@interlynk.io](mailto:support@interlynk.io). See [contribution guidance](CONTRIBUTING.md) and [rights and attribution](NOTICE.md).
