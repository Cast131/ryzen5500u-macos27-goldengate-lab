# Ryzen 5 5500U — macOS 27.2 (Golden Gate) Lab

Repositorio técnico con configuraciones sanitizadas, mapa USB codeless y hallazgos de bring-up para **macOS 27.2 Golden Gate (`Darwin 27.2.0`, build `26B123`)** en laptop HP con AMD Ryzen 5 5500U, manteniendo **macOS 26.7.3 Tahoe** intacto en dual-boot mediante aislamiento por `MaxKernel` en OpenCore.

> **Estado actual del proyecto:** **En pausa** hasta que maduren futuras betas de NullMoth Liberator (`nullmoth/liberator#15`) y actualizaciones del stack gráfico/kernel para Ryzen APU en Darwin 27.x.

---

## Hardware de pruebas

| Componente | Especificación | Notas de ubicación / PCI / ACPI |
| --- | --- | --- |
| Equipo / Placa | HP Laptop (placa `887A`) | 12 GB RAM, NVMe SK hynix BC711 |
| CPU | AMD Ryzen 5 5500U (6C/12T) | Arquitectura Lucienne / Renoir |
| iGPU | AMD Radeon RX Renoir / Vega 7 | `1002:164C`, 2 GB VRAM (UMAF) |
| Audio | Realtek ALC236 + micrófono AMD | En 27.2 vía `NMXAudio` + `AMDMicrophone` |
| Wi-Fi | Realtek RTL8822CE (`10ec:c822`) | `PCI0@0/GPP4@20002/WLAN@0` (`1:0:0`) |
| Bluetooth | Realtek Radio (`0bda:b00c`) | Controladora `XHC0@60000000`, puerto `HS04` (`@60400000`) |
| Red cableada (lab) | ASIX `AX88179B` USB-Ethernet | También validado adaptador secundario `USB 10/100 LAN` |
| Teclado interno | PS/2 integrado | `VoodooPS2Controller` + `VoodooPS2Keyboard` |
| Trackpad interno | I2C HID | Nodos ACPI `GPIO`, `I2CA`, `I2CD`, `TPD0@1` |

---

## Entorno dual-boot probado

| Sistema | Versión / Build | SMBIOS | Bootloader / Kit | Estado |
| --- | --- | --- | --- | --- |
| **OS 1 (Base estable)** | macOS 26.7.3 Tahoe (`25G342`, `Darwin 25.6.0`) | `MacBookPro16,2` | OpenCore `1.0.8` | 100 % operativo e intacto |
| **OS 2 (Laboratorio)** | macOS 27.2 Golden Gate (`26B123`, `Darwin 27.2.0`) | `Mac17,3` | Liberator Beta 12 / NullMoth `v3-kit` (`a2x r27 59495e81`, `graphics-path = apple`) + `A2XACPIPlatform` | Escritorio funcional en modo software (7 MB) |

Los volúmenes residen en el mismo contenedor APFS. La configuración compartida de OpenCore mantiene funcionales los kexts de Tahoe mediante `MaxKernel = 26.99.99` y habilita en `27.x` (`MaxKernel = 27.99.99` o `MinKernel = 27.0.0`) únicamente los bloques validados o en prueba.

---

## Tabla de estado de hitos en macOS 27.2

| Área / Bloque | Estado en 27.2 | Configuración de referencia | Resumen técnico |
| --- | --- | --- | --- |
| **Arranque base y escritorio** | **Funcionando** | `configs/config_B1_ps2_k27.plist` | Escritorio estable en modo framebuffer software (7 MB) sin `a2x_nondrv=1`, `boot-args` base `B1` y Parche AMD `14` (`_cpuid_set_cpufamily`) corregido. |
| **Teclado interno PS/2** | **Funcionando** | `configs/config_B1_ps2_k27.plist` | `VoodooPS2Controller.kext` + `VoodooPS2Keyboard.kext` (`2.3.7`) con `MaxKernel = 27.99.99`. |
| **Audio y micrófono** | **Funcionando** | Integrado en `v3-kit` (`AuxKC`) | Realtek ALC236 vía `NMXAudio` + micrófono vía `AMDMicrophone`. |
| **Red cableada USB** | **Funcionando** | Nativo / USB | `ASIX AX88179B` (`en2`) y dongle `USB 10/100 LAN` operativos para descargas y pruebas. |
| **Aislamiento Tahoe / 27.2** | **Funcionando** | Todos los `configs/*.plist` | Tahoe `26.7.3` mantiene intactos todos sus kexts (`MaxKernel = 26.99.99`) y respaldo separado en `EFI/OC-26`. |
| **USBMap + Bluetooth (`0bda:b00c`)** | **Preparado (sin prueba final)** | `configs/config_B1_ps2_usb_bt_k27.plist` | `usbmap/Info_dual_MacBookPro16_2_Mac17_3.plist` añade `Mac17,3-XHC0` (`HS04` en `@60400000`) y `Mac17,3-XHC2`, junto con `RealtekBluetoothFirmware` + `BlueToolFixup` en `27.99.99`. |
| **Trackpad I2C (`VoodooI2C`)** | **Bloqueado (pausado)** | `configs/config_B1_ps2_i2c*.plist` | `A2XACPIPlatform` publica `GPIO`, `I2CA`, `I2CD` y `TPD0@1`, pero causa bloqueo silencioso en IOKit (~28–30 s) tras `auxkcload` y antes de `WindowServer`, sin kernel panic, tanto en interrupción como con `-vi2c-force-polling`. |
| **Wi-Fi interno (`AirportRTW`)** | **Bloqueado (pausado)** | `configs/config_B1_ps2_wifi_k27.plist` | Nodo PCIe `10ec:c822` presente (`1:0:0`) y `0/1115` símbolos faltantes por nombre en `BootKernelExtensions.kc`, pero `IO80211Controller` cambió vtable/métodos entre 26.5 y 27.2 (`scanStarted`/`scanDone` eliminados, `setExtendedChipCounterStats` alterado, +8 métodos). Requiere recompilar contra Darwin 27.2. |
| **Gráficos Metal (`NootedRed`)** | **Pausado (`26.99.99`)** | `MaxKernel = 26.99.99` | Con `NootedRed 0.9.0` + `a2x_nondrv=1` (`B1b`/`B2`), `WindowServer` falla en `CoreDisplay` (`Failed to create MetalDevice`). Con stack `0.9.3` (`r1`), `nred-metal-probe` pasó 100 % en `164C`, pero la sesión gráfica volvió a pantalla negra (`CoreDisplay` + `AMDBacklight=0` en eDP + issues abiertos en `liberator#15`). |
| **Energía y `RestrictEvents`** | **Pendiente** | — | Por probar al retomar: `RestrictEvents` (`[14]`), `SMCBatteryManager` (`[21]`), `ECEnabler` (`[22]`), `BrightnessKeys` (`[32]`). |

---

## Estructura del repositorio (sanitizada)

Este repositorio **no** incluye binarios propietarios de Apple, `KernelCollections`, carpetas binarias `Kexts/`, logs personales ni identificadores de SMBIOS (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` reemplazados por `REDACTED_*`).

```text
.
├── README.md
├── docs/
│   └── TECHNICAL_FINDINGS.md
├── configs/
│   ├── config_B1_ps2_k27.plist              # Base estable validada (escritorio + PS/2)
│   ├── config_B1_ps2_i2c_k27.plist          # Experimento Bloque 2: VoodooI2C (cuelgue ~28-30 s)
│   ├── config_B1_ps2_i2c_poll_k27.plist     # Experimento Bloque 2 + -vi2c-force-polling (cuelgue)
│   ├── config_B1_ps2_wifi_k27.plist         # Experimento AirportRTW 2.3.3 aislado (no cargó)
│   └── config_B1_ps2_usb_bt_k27.plist       # Preparado Bloque 3: USBMap Mac17,3 + Bluetooth
└── usbmap/
    ├── Info_pre_Mac17_3.plist               # Info.plist original (solo MacBookPro16,2)
    └── Info_dual_MacBookPro16_2_Mac17_3.plist # Info.plist dual (MacBookPro16,2 + Mac17,3)
```

---

## Inventario de kexts de referencia (versiones y `MaxKernel`)

Estado correspondiente a `configs/config_B1_ps2_usb_bt_k27.plist`:

| Índice | Kext (`BundlePath`) | Versión | Enabled | MinKernel | MaxKernel | Rol |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `a2x_exec_hook.kext` | kit `v3` | `True` | `27.0.0` | `''` | Hook de ejecución `a2x` (NullMoth) |
| `1` | `Lilu.kext` | `1.7.2` | `True` | `''` | `''` | Inyector/parcheador base |
| `2` | `BroadTek.kext` | `0.3.0` | `True` | `22.0.0` | `26.99.99` | Privacidad LL Bluetooth (solo <=26) |
| `3` | `AMFIPass.kext` | `1.4.1` | `True` | `''` | `26.99.99` | Solo <=26 (en 27 usa `amfi=0x80`) |
| `4` | `AirportRTW.kext` | `2.3.3` | `True` | `25.0.0` | `26.99.99` | Wi-Fi RTL8822CE (pausado para 27) |
| `5` | `IOSkywalkFamily.kext` | `1.0` | `True` | `''` | `24.99.99` | Solo <=24 |
| `6` | `IO80211FamilyLegacy.kext` | `1200.12.2b1` | `True` | `''` | `24.99.99` | Solo <=24 |
| `7` | `VirtualSMC.kext` | `1.3.8` | `True` | `''` | `''` | Emulación SMC |
| `8` | `AMDRyzenCPUPowerManagement.kext` | `3.46.0` | `True` | `''` | `26.99.99` | Solo <=26 (27 usa `A2XCPUPM`) |
| `9` | `SMCAMDProcessor.kext` | `3.46.0` | `True` | `''` | `26.99.99` | Solo <=26 |
| `10` | `SMCLightSensor.kext` | `1.3.8` | `True` | `''` | `26.99.99` | Solo <=26 |
| `11` | `GenericUSBXHCI.kext` | `1.3.0b2` | `True` | `''` | `26.99.99` | Solo <=26 |
| `12` | `AppleMCEReporterDisabler.kext` | `1.2` | `True` | `''` | `''` | Desactiva AppleMCEReporter en AMD |
| `13` | `ForgedInvariant.kext` | `1.5.0` | `True` | `''` | `26.99.99` | Solo <=26 |
| `14` | `RestrictEvents.kext` | `1.1.6` | `True` | `''` | `26.99.99` | Pendiente probar en 27 |
| `15` | `PC711Probe.kext` | `1.8.1` | `True` | `20.0.0` | `24.99.99` | Solo <=24 |
| `16` | `VoodooPS2Controller.kext` | `2.3.7` | `True` | `''` | `27.99.99` | **Activo en 27** (teclado PS/2) |
| `17` | `VoodooPS2Controller.../VoodooInput.kext` | `1.1.6` | `True` | `''` | `26.99.99` | Pausado en 27 (bloque I2C) |
| `18` | `VoodooPS2Controller.../VoodooPS2Keyboard.kext` | `2.3.7` | `True` | `''` | `27.99.99` | **Activo en 27** (teclado interno) |
| `19` | `VoodooPS2Controller.../VoodooPS2Mouse.kext` | `2.3.7` | `True` | `''` | `26.99.99` | Solo <=26 |
| `20` | `VoodooPS2Controller.../VoodooPS2Trackpad.kext` | `2.3.7` | `True` | `''` | `26.99.99` | Solo <=26 |
| `21` | `SMCBatteryManager.kext` | `1.3.8` | `True` | `''` | `26.99.99` | Pendiente probar en 27 |
| `22` | `ECEnabler.kext` | `1.0.6` | `True` | `''` | `26.99.99` | Pendiente probar en 27 |
| `23` | `NootedRed.kext` | `0.9.0` | `True` | `''` | `26.99.99` | Pausado para 27 |
| `24` | `AppleALC.kext` | `1.9.8` | `False` | `''` | `24.99.99` | Desactivado |
| `25` | `SimpleHDA.kext` | `1.0.3` | `True` | `25.0.0` | `26.99.99` | Audio en Tahoe (`27` usa `NMXAudio`) |
| `26` | `NVMeFix.kext` | `1.1.3` | `True` | `''` | `26.99.99` | Solo <=26 |
| `27` | `VoodooI2C.../VoodooGPIO.kext` | `1.1` | `True` | `''` | `26.99.99` | Pausado en 27 (bloque I2C) |
| `28` | `VoodooI2C.../VoodooI2CServices.kext` | `1` | `True` | `''` | `26.99.99` | Pausado en 27 (bloque I2C) |
| `29` | `VoodooI2C.../VoodooInput.kext` | `1.1.6` | `False` | `''` | `''` | Desactivado (evita duplicado) |
| `30` | `VoodooI2C.kext` | `2.9.1` | `True` | `''` | `26.99.99` | Pausado en 27 (bloque I2C) |
| `31` | `VoodooI2CHID.kext` | `1` | `True` | `''` | `26.99.99` | Pausado en 27 (bloque I2C) |
| `32` | `BrightnessKeys.kext` | `1.0.3` | `True` | `''` | `26.99.99` | Pendiente probar en 27 |
| `33` | `NullEthernet.kext` | `1.0.9` | `True` | `''` | `26.99.99` | Solo <=26 |
| `34` | `RealtekRTL8822C.kext` | `0.0.6` | `False` | `''` | `''` | Desactivado |
| `35` | `RealtekBluetoothFirmware.kext` | `1.0.0` | `True` | `''` | `27.99.99` | **Preparado Bloque 3** (BT `0bda:b00c`) |
| `36` | `BlueToolFixup.kext` | `2.8.1` | `True` | `21.0.0` | `27.99.99` | **Preparado Bloque 3** (BT macOS) |
| `37` | `RTL8822CEBtCoex.kext` | `1.0.0` | `False` | `''` | `''` | Desactivado |
| `38` | `USBMap.kext` | `1.0` | `True` | `''` | `27.99.99` | **Preparado Bloque 3** (`Info_dual_*`) |
| `39`–`46` | Kexts `v3-kit` NullMoth (`A2XACPIPlatform`, `NetArm2x86IOAPIC`, `efiruntime`, `efinvram`, `smbios`, `NativeUSBHIDRoute`, `A2XCPUPM`, `NMXRTC`) | kit `v3` | `True` | `27.0.0` | `''` | Infraestructura de plataforma 27.2 |

---

## Guía rápida para retomar el proyecto

1. **Punto de partida seguro:**
   - Si deseas regresar al último estado 100 % validado al instante, parte de `configs/config_B1_ps2_k27.plist` (restaurando tus valores reales de `PlatformInfo -> Generic / DataHub / PlatformNVRAM / SMBIOS`).
   - El EFI actualmente desplegado corresponde a `configs/config_B1_ps2_usb_bt_k27.plist` + `usbmap/Info_dual_MacBookPro16_2_Mac17_3.plist`.
2. **Al volver a encender / actualizar:**
   - Probar en vivo si `0bda:b00c` enumera en `XHC0@60400000` (`ioreg -p IOUSB -w0`) y empareja bajo `RealtekBluetoothFirmware` + `BlueToolFixup`.
   - Probar el bloque de energía (`[21]`, `[22]`, `[32]`) y `[14] RestrictEvents.kext` por bloques aislados.
   - Revisar `nullmoth/liberator` (releases > Beta 12 y seguimiento de `nullmoth/liberator#15`) y actualizaciones de `NootedRed` para Darwin 27 (`stack r2+`, soporte `A14RegionABI`/Finder y backlight eDP).
   - Para Wi-Fi RTL8822CE, recompilar `AirportRTW` contra encabezados/SDK y vtable de `IO80211Family` (`1200.13.1`) de Darwin 27.2.
