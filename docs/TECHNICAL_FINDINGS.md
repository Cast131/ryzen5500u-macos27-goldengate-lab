# Hallazgos Técnicos — macOS 27.2 Golden Gate (Ryzen 5 5500U / HP 887A)

Este documento reúne el diagnóstico comprobado durante las pruebas de bring-up en **macOS 27.2 (`26B123` / `Darwin 27.2.0`)** sobre OpenCore `1.0.8` y NullMoth `v3-kit` (`a2x r27 59495e81`).

---

## 1. Desbloqueo inicial de arranque (Parche AMD 14 y kexts base)

- **Parche 14 (`algrey | _cpuid_set_cpufamily | Force CPUFAMILY_INTEL_PENRYN | 11.3+`):** originalmente congelaba en `#[EB|LOG:EXITBS:START]` porque tenía `MaxKernel = 25.99.99` y un espacio final erróneo en `Base` (`"_cpuid_set_info "`). Al quitar el espacio final y subir `MaxKernel` a `27.99.99`, coincidió y arrancó el kernel 27.2.
- **Aislamiento de kexts de terceros:** los kexts de Tahoe no adaptados mantenían ocupado IOKit o disparaban watchdog (`a2x-panic0..2`). Limitar a `MaxKernel = 26.99.99` los bloques no esenciales permitió que IOKit completara `busy 0` y lanzara `WindowServer` / `loginwindow`.

---

## 2. Gráficos: `NootedRed 0.9.0` vs. Stack experimental `0.9.3` (`r1`)

### `NootedRed 0.9.0` (`B1` vs. `B1b`/`B2`)
- **Sin `a2x_nondrv=1` (`B1`):** `IONDRVFramebuffer` reclama la pantalla en modo software (7 MB), `WindowServer` alcanza `com.apple.windowserver.active` y el escritorio carga estable con teclado PS/2 y audio/micrófono.
- **Con `a2x_nondrv=1` (`B1b` y `B2` con `-NRedPatchAllProcs`):** `NootedRed` + kexts AMD publican `IOAccelerator` en ~2 s sin kernel panic, pero `WindowServer` entra en bucle `SIGABRT` en:
  ```text
  Assertion failed: (Failed to create MetalDevice (non-null)), function Display, file .../CoreDisplay/Display/Display.cpp, line 3228.
  ```
  El parche de usuario `SrdShared`/`UserSurfaceSync` para `AMDRadeonX5000MTLDriver.bundle` en `0.9.0` no activa para Darwin ≥ 26 (y `-NRedPatchAllProcs` solo omite el filtro de proceso `x86_64` para `WindowServer` `arm64e`).

### Stack experimental `0.9.3` (`hrx114514x/NootedRed`, `experimental-darwin27-stack-r1`)
- **`nootedred-gpu-loader.log`:** `nred-auxkcload` cargó `AuxiliaryKernelExtensions.kc` con `5/5` extensiones AMD (`AMDRadeonServiceManager`, `AMDRadeonX5000`, `AMDRadeonX5000HWServices`, `AMDRadeonX5000HWLibs`, `AMDRadeonX6000Framebuffer`) y salió con `status 0`.
- **`nootedred-metal.log`:** `nred-metal-probe` pasó al **100 %** en `AMD Radeon RX Renoir Graphics` (`164C`): `NRedMetalCompat descriptor ABI adapter installed (Sequoia AMD X5000 callers only)`, compilación de shader, render pipeline, lectura de 16 píxeles verdes (`0,255,0,255`) y cómputo de 16 palabras (`wait_status=0`).
- **Fallo visual:** pese a que `WindowServer 196` respondió inicialmente `com.apple.windowserver.active` (`lw-gate` lanzó `loginwindow`), la instancia `WindowServer 197` abortó nuevamente en `CoreDisplay_CreateDisplayForCGXDisplayDevice` (`Failed to create MetalDevice (non-null)`), sumado a `AMDBacklight=0` en `com.apple.Boot.plist`, `boot-args` heredados de `B2` en NVRAM OpenCore y problemas aún abiertos en `nullmoth/liberator#15` (crashes `SIGSEGV` en Finder y parpadeo en Liquid Glass). Se ejecutó rollback completo (`state: rolled-back`).

---

## 3. Auditoría técnica de `VoodooI2C` (Bloque 2)

En `macOS 27.2`, `A2XACPIPlatform` publica correctamente los nodos `GPIO`, `I2CA`, `I2CD` y `TPD0@1`. Sin embargo, al habilitar en `27.99.99` el bloque (`[17] VoodooInput`, `[27] VoodooGPIO`, `[28] VoodooI2CServices`, `[30] VoodooI2C`, `[31] VoodooI2CHID`), el arranque se detuvo en verbose (~28–30 s) tanto en modo normal como con `-vi2c-force-polling`.

Evidencia recogida en logs de `macOS 27 - Data` y NVRAM:
- `auxkcload.log`: finalizó correctamente en `boot+15.645 s` (`10 of 10 extension(s) running`).
- `nullmoth-ws-gate.log`: registró únicamente `waiting for Apple's graphics accelerator (up to 300 s)` y nunca llegó a `IOKit is quiet` ni lanzó `WindowServer`.
- `a2x-keepalive.log`: cero latidos registrados durante el intento.
- `DiagnosticReports` y NVRAM (`a2x-panic0..2` y `AAPL,PanicInfo000K..N` decodificados en flujo XNU 7-bit LSB): confirmaron que **no hubo kernel panic nuevo** (los registros existentes en NVRAM eran anteriores: panic `A3` en `configd` con `a2x_conlive=1` y un panic previo de `AirPortRTW`/`IO80211FamilyLegacy`).

Conclusión: el atasco no ocurre en `WindowServer` ni por una falla de ABI que dispare panic, sino por un **deadlock silencioso dentro de IOKit** al inicializar `VoodooGPIO` / `VoodooI2C` / `VoodooI2CHID` bajo `A2XACPIPlatform` / `NetArm2x86IOAPIC`.

---

## 4. Auditoría de ABI de `AirportRTW.kext` (`2.3.3`)

El nodo PCIe de la Realtek RTL8822CE (`10ec:c822`) aparece asignado en `1:0:0`. Al probar `AirportRTW.kext` aislado (`configs/config_B1_ps2_wifi_k27.plist`), el sistema llegó al escritorio sin cuelgues, pero `kextstat` mostró `IOSkywalkFamily` cargado sin `AirportRTW` ni `IO80211Family`.

### Comparación de versiones y símbolos contra `BootKernelExtensions.kc` (27.2)

| Dependencia (`OSBundleLibraries`) | Versión pedida | 27.2 `BootKC` (`CFBundleVersion` / `compat`) | Símbolos en `BootKC` |
| --- | --- | --- | --- |
| `com.apple.iokit.IO80211Family` | `1.5.0` | `1200.13.1` / `1.0` (`prelinked = True`) | `12,350` |
| `com.apple.iokit.IOSkywalkFamily` | `1.0` | `1.0` / `1.0` (`prelinked = True`) | `2,203` |
| `com.apple.driver.corecapture` | `1.0.0` | `1.0.4` / `1.0` (`prelinked = True`) | `814` |
| `com.apple.iokit.IONetworkingFamily` | `3.2` | `3.4` / `1.0.0b1` (`prelinked = True`) | `981` |
| `com.apple.iokit.IOPCIFamily` | `2.9` | `2.9` / `1.0.0b1` (`prelinked = True`) | Presente |

- **Símbolos indefinidos (`nm -u` en binario `AirportRTW`):** **`0 / 1,115`** faltantes en `BootKernelExtensions.kc` de 27.2 (`0` símbolos eliminados usados por `AirportRTW`).
- **Diferencias de C++ / clases base detectadas (`Tahoe 26.7.3` → `macOS 27.2`):**
  - **`com.apple.iokit.IO80211Family`** (`71` símbolos eliminados, `468` añadidos):
    - En `IO80211Controller`: eliminados `scanStarted(scanSource, apple80211_scan_data*)` y `scanDone(scanSource, int)`; modificada la firma de `setExtendedChipCounterStats(apple80211_stat_report*, void*)` → `(..., void*, unsigned long, unsigned int)`; añadidos 8 métodos (`sendRanging`, `setVirtualIfState`, `getCardCapabilities`, `postMessageOutOfOrder`, `getTotalRxUnicastFrames`, `getSharedPeerCacheManager`, `reportsPerInterfacePeerCacheLimits` y el nuevo `setExtendedChipCounterStats`). `AirportRTW` hereda directamente de `IO80211Controller` (`__ZTV17IO80211Controller`), consume los 16 slots `_RESERVEDIO80211Controller0..15`, e interactúa con `IO80211SkywalkInterface`, `IO80211VirtualInterface`, `IO80211InfraInterface` y `IO80211AWDLProtocol`/`IO80211InfraProtocol`.
  - **`com.apple.iokit.IOSkywalkFamily`** (`3` eliminados, `11` añadidos): `IOSkywalkNetworkBSDClient::enableInterface`, `powerOnInterface` y `adjustInterfaceEnable` añadieron un parámetro `unsigned int`.
  - **`com.apple.iokit.IOPCIFamily`** (`5` eliminados, `9` añadidos): eliminados `isInitializing`, `busyStateChange`, `pauseTimerHandler`; añadidos `lookupCapability`, `waitForPauseReady`, `__CopyDeviceMemory`, entre otros.

**Conclusión:** aunque los nombres de los 1,115 símbolos existen, la compilación actual (`DTSDKName = macosx26.5`) no puede garantizar compatibilidad de vtable C++ con `IO80211Controller` de Darwin 27.2 y requiere recompilación contra sus headers/ABI.

---

## 5. Mapa USB (`XHC0` / `XHC2`) y Bluetooth `0bda:b00c`

Durante la inspección de `ioreg -p IOUSB -w0`:
1. **`XHC2@80000000` (`AppleUSBXHCIPCI`) vacío no es un bug de 27.2:** también aparece vacío en Tahoe 26.7.3 (ningún puerto conectado en `@80100000..@80600000`).
2. **Ubicación real del Bluetooth interno (`0bda:b00c`):** en Tahoe vive en la primera controladora **`XHC0@60000000`**, puerto **`HS04` (`@60400000`)**, con `UsbConnector = 255`, junto con la cámara (`HS03`, `@60300000`), `AX88179B` (`HS02`, `@60200000`) y puertos Type-C/USB 3 (`HS01`/`SS01`/`SS02`).
3. **Motivo por el que no enumeró en 27.2:**
   - `USBMap.kext` (`[38]`) tenía `MaxKernel = 26.99.99` y solo declaraba personalidades para `model = MacBookPro16,2`, mientras que macOS 27.2 arranca bajo `Mac17,3` (y `AppleUSBHostPlatformProperties.kext` en 27.2 solo contiene propiedades genéricas para hubs internos Apple).
   - `RealtekBluetoothFirmware.kext` (`[35]`) y `BlueToolFixup.kext` (`[36]`) seguían limitados a `MaxKernel = 26.99.99`.
4. **Solución preparada:** `usbmap/Info_dual_MacBookPro16_2_Mac17_3.plist` duplica las personalidades `XHC0` y `XHC2` bajo `Mac17,3-XHC0` y `Mac17,3-XHC2` conservando `MacBookPro16,2-*` para Tahoe, junto con `[35]`, `[36]` y `[38]` en `MaxKernel = 27.99.99` en `configs/config_B1_ps2_usb_bt_k27.plist` (listo para probar al retomar).
