---
sidebar_position: 5.5
---

# Offline releases and boot startup

OpenEmber provides reusable offline packaging, versioned installation, manual rollback, and systemd integration. Products declare their executables, assets, launch configuration, installation paths, and hardware prerequisites. This guide uses the quadruped product as an example. Each product must verify target-system compatibility, cold boot, and operation without its development environment.

## Framework and product responsibilities

| Layer | Responsibility |
| --- | --- |
| `openember-cli` | Global `ember` entry point, environment selection, and completion; forwards workspace commands to the selected core |
| `openember` | `ember package`, CMake metadata, installer, version-pinned runtime entry point, and systemd template |
| Product | `products/<model>/release.json`, runtime targets/assets, launch configuration, instance preparation, and prerequisite services |

Kconfig selects build capabilities, launch defines the process topology, and the release declaration selects deliverables. The packager collects explicit targets instead of scanning the entire `bin` directory. It does not maintain a second dependency graph for nodes.

## Product integration and packaging

After defining runtime targets in the product's top-level CMake file, export them through the framework. The updated product scaffold includes this integration and an example declaration:

```cmake
include("${OPENEMBER_DIR}/cmake/OpenEmberRelease.cmake")
openember_export_release_targets()
```

Configuration generates `release-targets.json` and `build-metadata.json`. The main fields in `products/<model>/release.json` are:

| Field | Meaning |
| --- | --- |
| `application` / `model` | Application identifier and model |
| `install_root` / `log_root` | Default installation and log roots |
| `targets` | Configured and built CMake executable targets, including `launch_manager` |
| `launch` / `resources` | Relative launch path within the bundle and files/directories to collect |
| `asset_roots` | External asset roots supplied explicitly when packaging |
| `system` | Target operating-system requirements |
| `required_files` | Required device configuration and credentials |
| `environment` / `device_environment` | Runtime environment and keys permitted as device overrides |
| `service` | Service name and product-declared prerequisite services |
| `activation.prepare` | Optional product instance-file preparation script |

Build the declared targets first, then package on a Linux host matching the target architecture:

```bash
ember package --product P05W_C0_HW1D0 \
  --build-dir build/aarch64/P05W_C0_HW1D0 \
  --release 0.1.0-demo.1 --output dist \
  --asset-root policy=/path/to/policy-models \
  --asset-root onnxruntime=/path/to/onnxruntime
```

These asset roots belong to the P05W declaration; other products supply their own declared roots. Output consists of a `.tar.gz` and adjacent `.sha256` file. The archive contains executable `activate.sh`, `install.sh`, and `payload/`. Existing archives are not overwritten. Packaging does not implicitly build or install software.

The payload includes executables, shared libraries, default configuration, declared policy/Web assets, licenses, and `manifest.json`. ELF dependencies resolve against the release's `lib`; the loader, libc, and other declared system dependencies must be supplied by a compatible target OS. Symbols are stripped unless `--keep-symbols` is selected.

Packaging does not invoke Git. Versions, compiler, architecture, Kconfig features, and `.config` / `config.cmake` hashes come from build metadata. CI may supply `OPENEMBER_SOURCE_REVISION`. A configuration hash does not uniquely identify source code, so a release identifier and actual deliverable hashes are still required. Device credentials and calibration are not public bundle assets.

The packaging host needs Python 3, CMake, `readelf`, `ldd`, `strip`, and sometimes `patchelf`. Device scripts use `/bin/sh`, GNU coreutils, find, awk, sed, and util-linux `flock`. Service management uses systemd; root performs the runtime-user preflight with `runuser`. Devices need neither Python, Bash, jq, Git, source code, nor the development CLI. Compatibility with every BusyBox image is not claimed.

## Device directories

P05W defaults to `/data/quadruped` for installation and `/data/log` for logs. Other products may declare different paths, and installation supports explicit overrides.

```text
/data/quadruped/
├── releases/<release-id>/   # Version-specific binaries, libraries, assets, defaults
├── current -> releases/<release-id>
├── config/                 # Device configuration, calibration, environment overrides
└── credentials/            # Device credentials

/data/log/<robot_id>/<run_id>/<node>.jsonl
```

Upgrades retain device configuration, credentials, logs, and previous releases. Startup resolves and pins the release directory; a running instance does not mix assets through a changing `current` link. Logs reuse the run records and rotation described in [Logging](./openember-logging.md).

## Installation and activation

Copy the archive and checksum onto local device storage, such as `/data/packages`. Verify before extracting, replacing this example version with the actual release identifier:

```bash
cd /data/packages
sha256sum -c quadruped-P05W_C0_HW1D0-0.1.0-demo.1-aarch64.tar.gz.sha256
tar -xzf quadruped-P05W_C0_HW1D0-0.1.0-demo.1-aarch64.tar.gz
cd quadruped-P05W_C0_HW1D0-0.1.0-demo.1-aarch64
sudo ./activate.sh
```

This combined entry point installs the bundle, prepares product instance files, registers the service, and performs a read-only preflight as the runtime user. It selects `current` only after success. By default, it neither starts the service nor enables boot startup. Runtime-user selection prefers `--user`, then the existing configured user, then the sudo caller. A first setup directly from a root login requires an explicit non-root user. The P05W hook imports only missing existing device configuration and credentials and accepts `--profile DIR`; it does not fabricate calibration or keys from templates.

`./install.sh install` only installs a release. Its `Not activated` output means selection and startup have not occurred; installation succeeded. Running `install.sh` without a subcommand prints a usage error. Use `activate.sh` for the combined flow. Packaging sets executable permissions on device scripts.

| Operation | Release selection and startup |
| --- | --- |
| `sudo ./install.sh install` | Install a candidate without changing `current` or starting services |
| `sudo ./install.sh activate <release-id>` | Select an installed release without starting it |
| `sudo ./activate.sh` | Install, prepare instance files, register the service, preflight, and select this bundle; do not start by default |
| `sudo systemctl start openember-quadruped.service` | Start the release selected by `current`; do not select the newest bundle or replace an already running process |
| `sudo systemctl enable openember-quadruped.service` | Enable boot startup without selecting a release or starting now |

Installation, activation, and service-configuration changes require the runtime lock and are rejected while software is running. Before upgrading, follow the product's sit/support, disable, and normal-stop procedure. Hardware preparation remains a product responsibility. Failure does not select the candidate, but may leave the candidate directory, imported files, or a unit for inspection. The first version does not offer full transactional rollback.

The installer prints enumeration, content verification, and copy progress. Running directly from NFS still depends on that mount. A network failure may block file operations on a hard NFS mount; progress messages do not fix network or kernel problems.

## Switching installed releases

Follow the product's sit/support, disable, and normal-stop procedure first. For a systemd instance, run `sudo systemctl stop openember-quadruped.service` and wait for shutdown to finish. Stop an independent tmux/development instance normally in its original terminal; stopping systemd does not stop those instances.

This example assumes `0.1.0-demo.2` is installed. Otherwise, first run `sudo ./install.sh install` from that bundle's extracted directory. Replace the bundle name, release identifier, and `<runtime-user>` with the intended release and configured non-root runtime account. Execute each step separately and stop if it fails:

```bash
cd /data/packages/quadruped-P05W_C0_HW1D0-0.1.0-demo.2-aarch64
sudo -u <runtime-user> /data/quadruped/releases/0.1.0-demo.2/openember-runtime.sh --root /data/quadruped --check
sudo ./install.sh --root /data/quadruped activate 0.1.0-demo.2
readlink -f /data/quadruped/current
sudo systemctl start openember-quadruped.service
systemctl status openember-quadruped.service --no-pager
```

`current` must point to the intended release. You can also use systemd's `MainPID` to check the running process's actual executable path. If the product Web UI reports a release identifier, it must match the intended release. Installing without activation leaves start using the old release; refreshing a browser cannot update an old backend.

Existing boot-enable settings are retained, and the next boot uses the newly selected release. If service declarations or instance preparation have changed, rerun `sudo ./activate.sh` while stopped, then start explicitly. Rollback follows the same stop, preflight, activate, and start sequence; verify that the older program supports the retained instance data.

## Starting and enabling boot startup

Once the site is ready for startup, choose an explicit command from the bundle directory:

| Command | Result |
| --- | --- |
| `sudo ./activate.sh` | Install and activate; do not start or enable boot startup |
| `sudo ./activate.sh --enable` | Install and activate; enable next-boot startup without starting now |
| `sudo ./activate.sh --start` | Install and activate; start now without changing the existing boot-enable state |
| `sudo ./activate.sh --start --enable` | Install and activate; start now and enable boot startup |

For an already installed, running service, change boot startup directly through systemd rather than repeating installation:

```bash
sudo systemctl enable openember-quadruped.service
systemctl is-enabled openember-quadruped.service
sudo systemctl start openember-quadruped.service
systemctl status openember-quadruped.service
journalctl -u openember-quadruped.service -b
```

`enable` does not start the service now; `start` does not guarantee next-boot startup. `enabled` confirms boot configuration, while actual reboot behavior still requires cold-boot acceptance. If combined activation fails at the runtime lock, its later `--enable` step did not execute.

systemd supervises the application as a whole; `launch_manager` manages node dependencies, readiness, and shutdown order. Products declare CAN/fan initialization prerequisites. For normal shutdown use `sudo systemctl stop openember-quadruped.service`. The template first signals the supervisor and allows product support-hold and operator-assisted completion, so stopping may wait for the operator.

Boot and service restarts restore software services without restoring motion authority, motor enable, or earlier actions. Service readiness, control-authority readiness, and permission to arm are separate: accepting requests does not mean asynchronous actuator authorization has completed. With fresh feedback confirming physical disable, motion can wait for backend readiness. ARM is rejected while unready, and recovery still requires an explicit operator action. Device self-check and service `active` status do not replace motion permission.

## Preflight and manual rollback

Replace `<runtime-user>` below with the non-root runtime account configured during installation. This read-only check creates no nodes, router, PID file, or run record, and does not access hardware or prove that motion is permitted:

```bash
sudo -u <runtime-user> /data/quadruped/current/openember-runtime.sh \
  --root /data/quadruped --check
```

For manual rollback, first stop normally according to the product procedure. From a trusted extracted bundle, select an installed previous release compatible with the current device configuration:

```bash
sudo ./install.sh --root /data/quadruped activate <previous-release-id>
sudo -u <runtime-user> /data/quadruped/current/openember-runtime.sh --root /data/quadruped --check
sudo systemctl start openember-quadruped.service
```

Rollback does not restore configuration or logs; an old executable may not support newer instance data. The first version excludes OTA, automatic health rollback, automatic calibration migration, OS images, and firmware upgrades. SHA-256 verifies integrity, not a release signature.

For the full declaration format and tool limits, see the core's [tools/release/README.md](https://github.com/openember/openember/blob/main/tools/release/README.md). Quadruped instance preparation is described in the product's [release-and-autostart.md](https://github.com/openember/openember-quadruped/blob/main/docs/release-and-autostart.md).
