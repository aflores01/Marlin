# Configuración Marlin 2.1.3 — Ender 3 Pro / MKS Robin E3D / TMC2209 / CR Touch

Este documento resume los cambios realizados sobre Marlin 2.1.3 (tag `2.1.3`, commit `1f3bcf2`) para la impresora **Ender 3 Pro** con placa **MKS Robin E3D**, drivers **TMC2209** en UART, sonda **CR Touch**, pantalla stock y tarjeta SD.

## Hardware objetivo

| Componente | Configuración |
| --- | --- |
| Impresora | Ender 3 Pro (220 × 220 × 250 mm) |
| Placa | `BOARD_MKS_ROBIN_E3D` (STM32F103RC) |
| Puerto serie | `SERIAL_PORT 1` |
| Drivers | `TMC2209` en X, Y, Z y E0 (UART por software, 19200 baud) |
| Sonda | CR Touch (`BLTOUCH`) en `SERVO0_PIN` / `Z_MIN_PROBE_PIN` |
| Pantalla | `CR10_STOCKDISPLAY` (12864 stock Ender 3/CR-10) |
| Almacenamiento | SD onboard (`ONBOARD`), EEPROM por emulación de flash |

> Si la placa es la **Robin E3D V1.1**, cambiar `MOTHERBOARD` a `BOARD_MKS_ROBIN_E3D_V1_1`.
> Si la pantalla es una **MKS MINI12864**, cambiar `CR10_STOCKDISPLAY` por `MKS_MINI_12864`.

## Cambios en `Marlin/Configuration.h`

### Placa y drivers
- `MOTHERBOARD BOARD_MKS_ROBIN_E3D`
- `SERIAL_PORT 1`
- `X_DRIVER_TYPE`, `Y_DRIVER_TYPE`, `Z_DRIVER_TYPE`, `E0_DRIVER_TYPE` = `TMC2209`

### Geometría y movimiento (Ender 3 Pro)
- `X_BED_SIZE 220`, `Y_BED_SIZE 220`, `Z_MAX_POS 250`
- `DEFAULT_AXIS_STEPS_PER_UNIT { 80, 80, 400, 93 }`
- `DEFAULT_MAX_ACCELERATION { 500, 500, 100, 5000 }`
- `DEFAULT_ACCELERATION 500`, `DEFAULT_RETRACT_ACCELERATION 500`, `DEFAULT_TRAVEL_ACCELERATION 500`
- `S_CURVE_ACCELERATION`

### CR Touch y nivelación
- `BLTOUCH`
- `USE_PROBE_FOR_Z_HOMING`
- `Z_MIN_PROBE_USES_Z_MIN_ENDSTOP_PIN` desactivado
- `NOZZLE_TO_PROBE_OFFSET { -44, -9, 0 }` (offset típico de soporte CR Touch en Ender 3; verificar y calibrar)
- `PROBING_MARGIN 10`
- `AUTO_BED_LEVELING_BILINEAR` con mallado 5 × 5
- `RESTORE_LEVELING_AFTER_G28`
- `Z_SAFE_HOMING`
- `G26_MESH_VALIDATION`
- `Z_MIN_PROBE_REPEATABILITY_TEST` (comando `M48`)
- `EXTRAPOLATE_BEYOND_GRID`
- `ABL_BILINEAR_SUBDIVISION`

### EEPROM y estadísticas
- `EEPROM_SETTINGS`
- `PRINTCOUNTER` (`M78`)

### SD, pantalla y pausa
- `SDSUPPORT`
- `SD_CHECK_AND_RETRY`
- `CR10_STOCKDISPLAY`
- `NOZZLE_PARK_FEATURE`
- `ADVANCED_PAUSE_FEATURE` (M600, M701/M702, pausa con park)

## Cambios en `Marlin/Configuration_adv.h`

### TMC2209
- `TMC_DEBUG` (`M122`)
- `MONITOR_DRIVER_STATUS` (M906/M911/M912/M122)
- Corriente por defecto 800 mA RMS (`M906` para ajustar)

### Sonda y calibración
- `PROBE_OFFSET_WIZARD` (asistente de Z-offset en LCD)
- `X_AXIS_TWIST_COMPENSATION`
- `G29_RETRY_AND_RECOVER` con recuperación personalizada (`G28`, sin `G12`)

### Babystep / Z-offset en vivo
- `BABYSTEPPING`
- `BABYSTEP_ZPROBE_OFFSET`
- `DOUBLECLICK_FOR_Z_BABYSTEPPING`
- `BABYSTEP_ALWAYS_AVAILABLE`
- `BABYSTEP_DISPLAY_TOTAL`
- `BABYSTEP_GFX_OVERLAY`
- `EP_BABYSTEPPING`

### SD y recuperación de energía
- `POWER_LOSS_RECOVERY` con `PLR_ENABLED_DEFAULT true`
- `SDCARD_SORT_ALPHA`
- `SCROLL_LONG_FILENAMES`
- `LONG_FILENAME_HOST_SUPPORT`
- `SD_REPRINT_LAST_SELECTED_FILE`
- `PARK_HEAD_ON_PAUSE`
- `ADVANCED_PAUSE_FANS_PAUSE`
- `FILAMENT_LOAD_UNLOAD_GCODES`

### Pantalla
- `LCD_INFO_MENU`
- `PREHEAT_SHORTCUT_MENU_ITEM`
- `LCD_ENDSTOP_TEST`
- `SOUND_MENU_ITEM`
- `STATUS_MESSAGE_SCROLLING`

### Host y extras
- `EMERGENCY_PARSER`
- `ADVANCED_OK`
- `M114_DETAIL`
- `REPORT_FAN_CHANGE`
- `CANCEL_OBJECTS` (`M486`)

## Compilación

```bash
pio run -e mks_robin_e3
```

Resultado de la última compilación:

- **Firmware:** `.pio/build/mks_robin_e3/Robin_e3.bin`
- **Flash:** 214 948 / 241 664 bytes (88.9 %)
- **RAM:** 12 004 / 49 152 bytes (24.4 %)
- **Estado:** SUCCESS

El archivo `Robin_e3.bin` se copia a la raíz de la tarjeta SD para flashearla desde el bootloader de la placa.

## Puesta en marcha y calibración recomendada

1. Retirar los **jumpers DIAG** de la placa si no se usa homing sensorless (aviso de compilación `DIAG_JUMPERS_REMOVED`).
2. Tras flashear, ejecutar `M502` y `M500` para inicializar la EEPROM con los valores nuevos.
3. Verificar offset XY del CR Touch y ajustar si el soporte no es el estándar:
   ```gcode
   M851 X-44 Y-9
   ```
4. Calibrar el Z-offset con el asistente de la pantalla o con `M851 Z<valor>` y guardar con `M500`.
5. Nivelar la cama con `G29` y guardar el mallado con `M500`.
6. Comprobar drivers con `M122` (UART TMC2209) y ajustar corriente con `M906` si es necesario.

## Features no activadas intencionalmente

- `SENSORLESS_HOMING`: requiere cableado DIAG y calibrar sensibilidad por eje.
- `LIN_ADVANCE`: requiere calibrar el factor K para el extrusor/bowden.
- `FWRETRACT`: gestionado normalmente por el slicer.
- `FILAMENT_RUNOUT_SENSOR`: la Ender 3 Pro no trae sensor de filamento de serie.
