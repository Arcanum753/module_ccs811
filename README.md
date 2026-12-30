# module_ccs811

Опциональный модуль датчика качества воздуха CCS811 (I2C) для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core).
/ Optional CCS811 air quality sensor module (I2C) for EspModular-Core.

## Features

- I2C addresses `0x5A`/`0x5B` with auto-detection; checks `HW_ID == 0x81`.
- Init: `APP_VALID` check, optional software reset, `APP_START`, drive mode 1 (`0x10`).
- Publishes availability, eCO2 and TVOC to the `core_state` resource bus; web page and terminal are read-only.
- Environmental compensation from `hdc1080.*` resources every 60 s when `module_hdc1080` is built in.
- Error handling with `ERROR_ID` and a 5-second re-init backoff.
- Web page `ccs811.html` with 1-second refresh; terminal command `ccs`.
- Burn-in is required after power-up; baseline is not persisted.
- Default I2C pins: ESP32 SDA=21/SCL=22, ESP8266 SDA=4/SCL=5.
- Platforms: ESP8266 and ESP32 (ESP32 tested); no config file.

## Resources (`core_state`)

| Resource | Type | Description |
|---|---|---|
| `ccs811.available` | BOOL, ro | Initialized, valid data, no error |
| `ccs811.eco2` | I32, ro | Equivalent CO₂, ppm |
| `ccs811.tvoc` | I32, ro | TVOC, ppb |

## Configuration

No config file.

## Web & Terminal

Web page: `ccs811.html` (`web/_menu.html`), readings refresh every second.

HTTP endpoints:

- `GET /ccs811/info` — state, address, status, error and readings (CVT);
- `GET /ccs811/read` — readings only (polled every second);
- `GET /ccs811/ver` — module version.

Terminal command `ccs` (`ccs help`): `ccs show` — state, address, status, eCO2 and TVOC.

## Installation

1. Clone this repository into `src/module_ccs811` (or run `python python/fetch_modules.py --env esp32-i2c-mapper`).
2. Add `+<module_ccs811/>` to the target env `src_filter`.
3. Add `src/module_ccs811/module_ccs811.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.
   Optional: add `module_hdc1080` for t/RH compensation.

## Macro example

```lua
every("*/30 * * * * *", function()
    print("CCS811", ccs811.available, ccs811.eco2, ccs811.tvoc)
end)
```

Ready-to-use cron examples: `module_macros/web/macros/sensors_15s.lua`,
`sensors_30s.lua`, `sensors_1m.lua`, `sensors_5m.lua`.

## Tested

2026-11-19, ESP32, env `esp32-i2c-mapper`, firmware `0.117.20261119_1754.2104`:

- Address `0x5A`, `HW_ID 0x81`.
- Readings after warm-up: `400-420 ppm` eCO2, `0-3 ppb` TVOC.
- Compensation confirmed in the log: `[M_CCS811] env compensation 29.4 C / 72.8 % -> ok`.
- Web pages/endpoints and terminal commands verified.
- Fixed during testing: drive mode is written as `0x10` (bits 6:4 of `MEAS_MODE`).

## Documentation

See [`AGENTS.md`](AGENTS.md) for architecture, requirements and limitations.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
