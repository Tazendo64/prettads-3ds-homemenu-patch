# PrettaDS 3DS Home Menu / CIA patch (USA)

Contenido:
- `1USA_HomeMenu_edited.cia` — CIA de Home Menu (USA, TitleID 0004003000008f02, CTR-N-HMME) proporcionado por el usuario.
- `3ds_homemenu.cxi` — NCCH/CXI extraído del CIA (para colocarlo como `sysdata/3ds_homemenu.cxi`).

## Qué se hizo
- Se extrajo el CXI del CIA y se colocó en:
  - `system/sysdata/3ds_homemenu.cxi`
  - `system/Citra/sysdata/3ds_homemenu.cxi`
  - `system/Citra/3ds_homemenu.cxi`
- El CIA puede instalarse desde PrettaDS con **"Instalar CIA en NAND"**.

## Limitación real de la build PrettaDS (v2.0.0, `libcitra_libretro_android.so`)
El propio núcleo reporta:
> "Este nucleo de 3DS (Citra) se compilo en Termux y necesita OpenSSL/Boost que no vienen en el APK. Hay que recompilarlo con esas librerias estaticas."

Por eso, aunque el Home Menu/CIA sea válido y la NAND/keys (`boot9/boot11/aes_keys.txt/seeddb`) sean reales, el Home/CIAs pueden no funcionar hasta reemplazar el core por un build libretro Citra arm64-v8a compilado con OpenSSL/Boost estáticos.

## Rutas BIOS/firmware (DS/DSi/GBA) que espera esta build
- `system/ds_pack/bios7.bin`, `bios9.bin`, `firmware.bin`
- `system/dsi_pack/bios7.bin`, `bios9.bin`, `firmware.bin`, `dsi_nand.bin`
- `system/gba_bios.bin`
- 3DS sysdata: `system/sysdata/boot9.bin`, `boot11.bin`, `aes_keys.txt`, `seeddb.bin`, `3ds_homemenu.cxi` (+ NAND descifrada real)

Desactivar **"Arranque directo (Saltar BIOS)"** para ver BIOS; para DSi usar modo consola DSi.
