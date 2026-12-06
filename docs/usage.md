# Generate a firmware SBOM

These commands use options in lynkctl v0.4.4. lynkctl detects the provider from the path you pass; select it explicitly with `--provider` when a tree contains several build systems.

## GNU Make

```sh
lynkctl generate ./firmware --provider gnu-make \
  --make-target all --evidence -o firmware.cdx.json
```

Pass build variables with repeated `--make-config-vars KEY=VALUE`. Reading a Makefile can run the helper commands it calls, including recursive Make. Use a trusted project and a controlled runner.

## CMake

Request File API metadata before configuring:

```sh
mkdir -p build/.cmake/api/v1/query
touch build/.cmake/api/v1/query/codemodel-v2
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
lynkctl generate . --provider cmake --cmake-build-dir ./build \
  --evidence -o firmware.cdx.json
```

Add the project's usual toolchain and board configuration arguments to the configure command. Use `--cmake-target NAME` when selecting one firmware target.

## IAR Embedded Workbench for Arm

```sh
lynkctl generate ./firmware.ewp --provider iar --iar-config Release \
  --evidence -o firmware.cdx.json
```

Configuration names must match the project. Use `--iar-all-configs -o ./sboms/` to emit separate files for all configurations.

## Keil µVision

```sh
lynkctl generate ./firmware/Application.uvprojx --provider keil-uvision \
  --keil-target Release --evidence -o firmware.cdx.json
```

Target names are exact and case-sensitive. For a multi-project workspace, pass the `.uvmpw` file and choose the member with `--keil-project`. Library targets (`.a`, `.lib`) produce a library SBOM. µVision, the compiler, and installed packs are not required; use `--keil-pack-root` to point at offline pack metadata.

## TI Code Composer Studio

```sh
lynkctl generate ./firmware --provider ccs --ccs-config Release \
  --evidence -o firmware.cdx.json
```

Keep referenced generated-build metadata and source paths available. Use `--ccs-build-dir` when it is outside the selected configuration directory, and `--ccs-path-prefix-map FROM=TO` when the project was created on another machine. Validated configurations are listed in the [README](../README.md#supported-toolchains).

## Application manifests

```sh
lynkctl generate ./app --provider npm --evidence -o app.cdx.json
```

Manifest providers read lockfiles and package metadata without running the package manager. Providers: `npm`, `python`, `go`, `cargo`, `maven`, `gradle`, `nuget`, `gem`, `php`, `lua`, `gleam`.

## Explain the result

- `--include-source-files --exclude-header-files`: include source-file components.
- `--vendored-root PATH`: treat a directory of third-party code (for example `Drivers/`) as vendored components; repeat for each root.
- `--exclude-unused`: drop components that are present but not linked into the image.
- `--evidence`: include supported identity and occurrence evidence.
- `--map-file ./build/firmware.map`: supply a matching linker map explicitly.
- `--distribution-file ./release/firmware.bin`: select the distributed artifact to hash.
- `--no-map`: intentionally omit map and link-info evidence.
- `--no-oss-index`: disable vendored open-source identification.
- `--strict`: fail on warnings as well as errors.
- `--overrides overrides.yaml`: set versions, licenses, CPEs, or BSI TR-03183-2 fields for components you have reviewed.

Run `lynkctl explain status` to see what each `interlynk:*status` property in the SBOM means.

Use build outputs from the same configuration and revision as the inspected metadata.
