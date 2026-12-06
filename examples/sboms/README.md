# Example SBOMs

These SBOMs were generated with the released **lynkctl v0.4.4** binary (Linux arm64, commit `14487040`) on Ubuntu 24.04, from the fixtures in lynkctl's regression suite. Each directory has:

- `sbom.cdx.json`: the SBOM exactly as lynkctl wrote it
- `command.txt`: the command, run from the fixture root

All four runs exited 0 with no errors, and all four SBOMs validate against the CycloneDX 1.6 schema (`cyclonedx validate`). Each run used a fixed timestamp (`--reproducible --timestamp 2026-12-02T00:00:00Z`). Add `--evidence` to your own runs to record where each component was found.

## STM32L452: one application, three builds

An STM32CubeMX application for the STM32L452RE (Cortex-M4F) that uses the STM32L4 HAL, CMSIS-DSP, and the vendored libcrc library. The source is an Interlynk demo project and is not published here.

| Example | Build | Components | Firmware image SHA-256 |
| --- | --- | --- | --- |
| [stm32l452-make-gcc](stm32l452-make-gcc/) | GNU Make + `arm-none-eabi-gcc` 13.2.1, linker map from the fixture | 9 | n/a: the fixture has no image, and lynkctl warns that it could not hash one |
| [stm32l452-cmake-gcc](stm32l452-cmake-gcc/) | CMake + `arm-none-eabi-gcc` 13.2.1, same sources, configured and built for this run | 9 | `8d5db8f5…f0838030b` |
| [stm32l452-make-iar](stm32l452-make-iar/) | GNU Make driving IAR `iccarm` 10.10.2, prebuilt IAR map and image (variant without libcrc) | 7 | `54cb2002…5a226` |

What to look for:

- **Make and CMake agree.** The two GCC builds report the same nine components and versions, even though lynkctl reads completely different build metadata.
- **The runtime follows the compiler.** GCC builds report `gcc`, `c_nano`, `m`, and `nosys`. The IAR build reports IAR DLib, ARM Runtime, and Math Library 10.10.2.628 and the IAR build of CMSIS-DSP (`iar_cortexM4lf_math`).
- **Unlinked code stays out.** The application includes STM32 HAL headers, but no HAL driver code is linked, so with `--exclude-unused` the HAL driver is not listed as a component.
- **Uncertainty is reported, not hidden.** libcrc could only be pinned to its `master` branch, so lynkctl reports `master` and warns that the version is a moving branch rather than guessing a release.

## TI TM4C123: Code Composer Studio

| Example | Build | Components | Firmware image SHA-256 |
| --- | --- | --- | --- |
| [tm4c123-ccs-hello](tm4c123-ccs-hello/) | CCS 12.8.1 managed build, TI Arm `armcl` 20.2.7.LTS, Debug configuration | 5 | `944defc4…e34f52` |

The SBOM reports the TM4C123GH6PM device, TivaWare 2.2.0.295, driverlib, the TI runtime library at the compiler's version, and the compiler itself as an excluded build tool. The project's `.ccsproject` file names compiler 18.12.2.LTS while the selected configuration uses 20.2.7.LTS; lynkctl reports the configuration's version and warns about the disagreement.

## Reproduce

The fixtures are not part of this repository. To try lynkctl on your own project, see the [firmware generation guide](../../docs/usage.md) and [request access](mailto:support@interlynk.io?subject=lynkctl%20access). See [Interlynk for embedded C/C++](https://www.interlynk.io/solutions/embedded-cpp) for the full product.
