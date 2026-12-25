# Contracts: INSTRUMENT.LCR

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `LCR` |
| `folder` | `INSTRUMENT.LCR` |
| `roles` | inputs, metering |
| `about` | LCR meters: component impedance. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `8_LCR`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 1 keys that map a model name to a BIM part.

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| 4263A | 50 | 6 | 6 | 20 | 65 | 0 |

### `<Model>.qualified.json` (bench evidence)

Files: `4263A.qualified.json`. Keys: `model`, `family`, `compiled`, `source`, `units`, `commands`, `refused`, `grab_qualified`.
Written by `_komand/compile_grab.py`; the generator makes `GRAB` from it (`_komand/generate_device_apis.py:386`).

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 4263A | 15800 | own table | 12 | 50 | 22 | 6 | 6 |

The port is `15000 + 8 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=LCR`: the whole command surface.
- `GET /api/instrument/LCR/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/LCR/<Model>` and `/run/apk/instruments/LCR.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/LCR/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/LCR/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `LCR.cad.json`, `LCR.dxf`, `LCR.json`, `LCR.probe.json`.

- `LCR.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- `.cad.json`, `.probe.json`, `.dxf`: the drawing, its probe points and the DXF export.
- Commands that the panel files name: `Measure_Reading`, `Read_IDN`, `Reset_Device`, `Set_Beeper`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.
At the time of this page it reports these files as different from BIM: `4263A/4263A.komand`, `gui/LCR.json`. A regeneration would replace them.

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check LCR`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 1. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `4263A` | `4263A.komand`, `4263A.qualified.json`, `4263A.scpi.json`, `Raw Commands.txt`, `SOURCES.md`, `commands_tree.md` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `manual`, `model`, `optional`, `roots`, `unresolved`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: `couples`, `kind`, `labels`, `needs`, `unit`, `values`.
- argument `kind` values: `bool`, `enum`, `integer`, `numeric`.
- `returns` keys: `count`, `fields`, `separator`, `type`, `unit`; `returns.type` values: `AARD`, `CRD`, `ERROR`, `NR1`, `NR3`.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): `4263A` `Measure_Reading`.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/LCR.cad.json` (409 lines)

- Widget `type`: `OcaBin` :3, `OcaTable` :12.
- Bus topics: `APK.audio/Gui/CaptureDrawing/LCR/groups` :128 (and 4 more under `APK.audio/Gui/CaptureDrawing/LCR/`); `APK.audio/System/CapturePoints/LCR/<serial>/<terminal>` :44 (and 5 more under `APK.audio/System/CapturePoints/LCR/`).

### `gui/LCR.json` (322 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `OcaSeparator` :245, `_GuiActuator` :24, `_GuiButtonToggle` :149, `_TextInput` :66.
- `komand_type`: `do` :65, `nab` :59, `set` :100.
- `sub_path`: `LCR` :2.
- `command`: `Measure_Reading` :23, `Read_IDN` :257, `Reset_Device` :106, `Set_Beeper` :239.
- `input_name`: `state_bool` :240.
- `converter`: `bool_on_off` :241.

### `gui/LCR.probe.json` (184 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27, `/api/poke` :62.
- Bus topics: `APK.audio/Gui/CapturePoints/LCR` :40; `APK.audio/System/CapturePoints/LCR/<serial>/<terminal>` :157 (and 5 more under `APK.audio/System/CapturePoints/LCR/`); `APK.audio/System/CapturePoints/Poke` :63; `APK.audio/System/CapturePoints/Sweep` :26.

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/LCR.json:62` | `AUDIO.komand/src/models.rs:31` |
| `converter` | `gui/LCR.json:241` | `AUDIO.komand/src/models.rs:35` |
| `enable` | `gui/LCR.json:59` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/LCR.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/LCR.json:240` | `AUDIO.komand/src/models.rs:33` |
| `komand_handler` | `gui/LCR.json:58` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_readout` | `gui/LCR.json:74` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:144` |
| `komand_type` | `gui/LCR.json:60` | `AUDIO.komand/src/models.rs:27` |
| `poke` | `gui/LCR.probe.json:61` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:168` |
| `refresh` | `gui/LCR.cad.json:118` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:196` |
| `source` | `gui/LCR.cad.json:119` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaSchematicRail.jsx:36` |
| `stream` | `gui/LCR.probe.json:63` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:409` |
| `sub_path` | `gui/LCR.json:61` | `AUDIO.komand/src/models.rs:29` |

KOMAND converters are `mhz_to_hz`, `hz_to_mhz`, `khz_to_hz`, `hz_to_khz`, `v_to_mv`, `mv_to_v`, `bool_on_off`, `bool_to_int`, `bool_off_on`, `bool_1_0` (`AUDIO.komand/src/converters.rs`, `converter_power` and `apply_converter`).

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 1 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
