# UEFI (Project Silicium) for Xiaomi Pad 6 Pro (`liuqin`)

**English** | [فارسی](#فارسی-persian)

---

## Status: **Boots to Graphical UEFI Menu (WIP / Experimental)**

This repository documents and builds an experimental **EDK2 / Project Silicium UEFI** image for the **Xiaomi Pad 6 Pro (`liuqin`)** powered by the **Qualcomm Snapdragon 8+ Gen 1 (`SM8475`)**.

The build is currently based on **[`qiumochen/uefi-zizhan`](https://github.com/qiumochen/uefi-zizhan)** (Xiaomi MIX Fold 2, also SM8475) and patched via GitHub Actions with `liuqin`-specific display parameters and workarounds.

> **Disclaimer:** Always test using `fastboot boot <image>.img` (RAM boot). Do **not** flash this to any permanent partition.

---

### What Works ✅
- **BootShim & DxeCore:** Successfully boots in RAM via `fastboot boot` (boot image **header version 4** + `sm8475-xiaomi-zizhan.dtb`).
- **Display (`SimpleFbDxe`):** Full panel initialization at **`1800x2880`** (portrait hardware stride; 32bpp). Both **Project Silicium `[Si]` logo** and the **UniXNU graphical boot menu** render sharply with clean colors.
- **Memory & Core Drivers:** Full RAM mapping (`0x800000000 - 0x900000000`), `UFSDxe`, `PartitionDxe`, `Fat`, `UsbBusDxe`, `XhciDxe`, `UsbMassStorageDxe`, `BdsDxe`, `GraphicsConsoleDxe`, and `TzDxeLA` load without crashing.
- **No Crash / Stable Boot:** Reaches the graphical menu consistently once `PmicDxe` is bypassed.

### What Does NOT Work Yet / Known Issues ⚠️
1. **`PmicDxe` / `SPMI` Crash (`FAR 0x0C717008`):**
   - Loading `PmicDxeLa.efi` (even after replacing both `SPMIDxe.efi` and `PmicDxeLa.efi` with real `xiaomi-liuqin` binaries from `Project-Aloha/BinariesBackup`) triggers:
     ```text
     Data abort: Synchronous external abort
     ESR: 0x96000010, FAR: 0x000000000C717008
     [0] SPMI.dll -> [1] PmicDxe.dll
     ```
   - **Current Workaround:** `PmicDxe` / `PmicDxeLa` is temporarily commented out in `.fdf`/`.inc` files to bypass the abort and reach the UEFI UI.
2. **Hardware Buttons (`Volume Up/Down`, `Power`):**
   - Because `PmicDxe` is disabled, `ButtonsDxe` logs:
     `ButtonsInit: Failed to locate PmicGpioProtocol, Status = (0xE)`.
   - **Current Limitation:** Menu navigation requires a **USB Keyboard** via Type-C OTG/hub until `PmicDxe`/`PmicGpioProtocol` is fixed.
3. **Display Orientation:**
   - The `Project Silicium` logo and `UniXNU` boot menu render upside-down (`180°` rotated) relative to the tablet's landscape orientation.
4. **9-Second Auto-Return:**
   - With no boot entry found, the `UniXNU` menu automatically counts down 9 seconds and executes `Return to Firmware`.
5. **No OS Boot Yet / No ACPI Tables:**
   - Windows ARM64 / Linux booting via this UEFI has not been configured or tested yet.

---

### How It Is Built (GitHub Actions)
1. Clone `qiumochen/uefi-zizhan` (with submodules) and `Project-Aloha/BinariesBackup` (`xiaomi-liuqin`).
2. Patch `Platforms/Xiaomi/zizhanPkg/zizhan.dsc`:
   - `PcdFrameBufferWidth|1800`
   - `PcdFrameBufferHeight|2880`
   - `USE_CUSTOM_DISPLAY_DRIVER = 0`
3. Comment out `PmicDxe` (and `WatchdogTimer` / `FeatureEnablerDxe`) in `.fdf`/`.inc` files to bypass the SPMI abort and keep the screen alive.
4. Build:
   ```bash
   python3 build_uefi.py -d zizhan -r RELEASE -c
   ```
5. Download the artifact `.img` from GitHub Actions and test safely:
   ```bash
   fastboot boot <filename>.img
   ```

---

### Key Technical Discoveries (For Contributors)
- **`FD_BASE` / `FD_SIZE`:** `uefi-zizhan` uses `UEFI FD = 0xA7100000` (unlike `mu_aloha_platforms` `WaipioPkg` default which silently rebooted on `liuqin`).
- **Boot Image Format:** `liuqin` (HyperOS / SM8475) requires Android boot image **`header_version 4`** with an appended DTB (`sm8475-xiaomi-zizhan.dtb`).
- **Real Framebuffer Address:** `Display Reserved = 0xB8000000` works on `liuqin`.
- **Panel Stride:** Physical hardware panel is **`1800x2880`** (setting `2880x1800` causes skewed/unreadable diagonal text).
- **Binaries Location:** `uefi-zizhan` pulls its DXE drivers from the `Binaries/` submodule (`Project-Silicium/Device-Binaries`), named **`PmicDxeLa.efi`** and **`SPMIDxe.efi`**.

---

### Roadmap / Next Steps for Contributors
1. **Fix `PmicDxe` / `SPMI` (`FAR 0x0C717008`):**
   - Investigate why `SPMI` triggers a synchronous external abort on `liuqin` (`SM8475`) — likely a missing/mismatched `ClockDxe`, `CmdDbDxe`, `RpmhDxe`, or `TZ/XPU` permission difference.
   - Restoring `PmicDxe` will automatically restore `PmicGpioProtocol` and make **hardware buttons (`ButtonsDxe`)** work.
2. **Create a Dedicated `liuqinPkg`:**
   - Separate `liuqin` cleanly from `zizhanPkg`, using `liuqin`'s real binaries from `Project-Aloha/BinariesBackup` and a real `liuqin` DTB (from [`yzddmr6/xiaomipad-6pro-mainline`](https://github.com/yzddmr6/xiaomipad-6pro-mainline)).
3. **Disable/Replace `UniXNU` or Fix Orientation:**
   - Switch to the standard Project Silicium UEFI Boot Manager (`UiApp` / `BootManagerMenuApp`) and rotate the framebuffer `180°`.
4. **Add ACPI Tables & Windows/Linux Testing:**
   - Port `SM8475` ACPI tables (DSDT/SSDT/MADT/GTDT) from `liuqin`'s Device Tree to attempt booting Windows 11 ARM64 or Mainline Linux via UEFI.

---

### Credits & References
- [`qiumochen/uefi-zizhan`](https://github.com/qiumochen/uefi-zizhan)
- [`Project-Silicium/Device-Binaries`](https://github.com/Project-Silicium/Device-Binaries)
- [`Project-Aloha/BinariesBackup`](https://github.com/Project-Aloha/BinariesBackup) (`xiaomi-liuqin`)
- [`Project-Aloha/mu_aloha_platforms`](https://github.com/Project-Aloha/mu_aloha_platforms)
- [`yzddmr6/xiaomipad-6pro-mainline`](https://github.com/yzddmr6/xiaomipad-6pro-mainline)

---
---

# فارسی (Persian)

**وضعیت فعلی: بوت کامل تا منوی گرافیکی UEFI (تجربی / در حال توسعه)**

این مخزن، مراحل و کدهای بیلد یک **بوت‌لودر UEFI (پروژه Project Silicium / EDK2)** برای تبلت **Xiaomi Pad 6 Pro (`liuqin`)** با پردازنده **Snapdragon 8+ Gen 1 (`SM8475`)** را مستندسازی می‌کند.

پایه بیلد فعلی روی **[`qiumochen/uefi-zizhan`](https://github.com/qiumochen/uefi-zizhan)** (میکس فولد ۲، هم‌چیپست SM8475) قرار دارد و از طریق **GitHub Actions** برای نمایشگر و سخت‌افزار `liuqin` پچ می‌شود.

> **هشدار:** همیشه فقط با دستور `fastboot boot <image>.img` (اجرای موقت در رم) تست کنید و **هیچ‌گاه** این فایل را روی پارتیشن‌های دستگاه فلش نکنید.

---

### مواردی که الان کار می‌کنند ✅
- **BootShim و هسته DXE:** بوت کامل و پایدار در رم از طریق `fastboot boot` (با **header_version 4** و `sm8475-xiaomi-zizhan.dtb`).
- **نمایشگر (`SimpleFbDxe`):** تصویر کاملاً شفاف و خوانا با رزولوشن سخت‌افزاری **`1800x2880`** (عمودی / ۳۲ بیتی). هم **لوگوی Project Silicium `[Si]`** و هم **منوی گرافیکی بوت (`UniXNU`)** بدون بهم‌ریختگی نمایش داده می‌شوند.
- **رم و درایورهای اصلی:** شناسایی کامل رم (`0x800000000 - 0x900000000`) و لود بدون خطای `UFSDxe`، `PartitionDxe`، `Fat`، `UsbBusDxe`، `XhciDxe`، `UsbMassStorageDxe`، `BdsDxe`، `GraphicsConsoleDxe` و `TzDxeLA`.
- **پایداری:** با غیرفعال کردن موقت `PmicDxe` دیگر کرشی رخ نمی‌دهد و مستقیماً وارد منوی گرافیکی می‌شود.

### مواردی که هنوز کار نمی‌کنند / مشکلات شناخته‌شده ⚠️
1. **کرش `PmicDxe` / `SPMI` (`FAR 0x0C717008`):**
   - لود کردن `PmicDxeLa.efi` (حتی پس از جایگزینی `SPMIDxe.efi` و `PmicDxeLa.efi` با باینری‌های واقعی `xiaomi-liuqin`) باعث خطای زیر می‌شود:
     ```text
     Data abort: Synchronous external abort
     ESR: 0x96000010, FAR: 0x000000000C717008
     [0] SPMI.dll -> [1] PmicDxe.dll
     ```
   - **راه‌حل موقت فعلی:** کامنت (غیرفعال) کردن `PmicDxe` / `PmicDxeLa` در فایل‌های `.fdf`/`.inc`.
2. **دکمه‌های فیزیکی (`Volume +/-` و `Power`):**
   - به دلیل غیرفعال بودن `PmicDxe`، درایور `ButtonsDxe` خطای `Failed to locate PmicGpioProtocol, Status = (0xE)` می‌دهد.
   - **محدودیت فعلی:** تا زمان رفع مشکل `PmicDxe`، برای جابجایی در منو به **کیبورد USB** (تبدیل OTG تایپ-سی) نیاز است.
3. **جهت تصویر:**
   - لوگوی `Project Silicium` و منوی `UniXNU` ۱۸۰ درجه چرخیده (برعکس) نمایش داده می‌شوند.
4. **شمارش معکوس ۹ ثانیه‌ای:**
   - به دلیل نبود سیستم‌عامل (`no boot entry found`)، منوی `UniXNU` بعد از ۹ ثانیه گزینه `Return to Firmware` را اجرا می‌کند و برمی‌گردد.
5. **نبود جداول ACPI و بوت سیستم‌عامل:**
   - هنوز ویندوز ۱۱ ARM یا لینوکس از طریق این UEFI بوت نشده‌اند.

---

### نحوه بیلد و تست (GitHub Actions)
1. کلون کردن مخزن `qiumochen/uefi-zizhan` (با ساب‌ماژول‌ها) و باینری‌های `xiaomi-liuqin` از `Project-Aloha/BinariesBackup`.
2. پچ کردن `Platforms/Xiaomi/zizhanPkg/zizhan.dsc`:
   - `PcdFrameBufferWidth|1800`
   - `PcdFrameBufferHeight|2880`
   - `USE_CUSTOM_DISPLAY_DRIVER = 0`
3. غیرفعال کردن موقت `PmicDxe` (و `WatchdogTimer` / `FeatureEnablerDxe`) در فایل‌های `.fdf`/`.inc`.
4. اجرای دستور بیلد:
   ```bash
   python3 build_uefi.py -d zizhan -r RELEASE -c
   ```
5. دانلود فایل `.img` از بخش Artifacts گیت‌هاب و تست با:
   ```bash
   fastboot boot <filename>.img
   ```

---

### کشفیات فنی مهم (برای ادامه‌دهندگان پروژه)
- **`FD_BASE`:** مخزن `uefi-zizhan` از آدرس `UEFI FD = 0xA7100000` استفاده می‌کند (برخلاف مقدار پیش‌فرض `WaipioPkg` در `mu_aloha_platforms` که روی `liuqin` باعث ری‌استارت فوری می‌شد).
- **ساختار ایمیج بوت:** تبلت `liuqin` نیازمند **`header_version 4`** به همراه فایل DTB متصل‌شده به انتهای کرنل (`sm8475-xiaomi-zizhan.dtb`) است.
- **آدرس Framebuffer:** آدرس `Display Reserved = 0xB8000000` روی `liuqin` کاملاً صحیح است.
- **رزولوشن/Stride واقعی پنل:** **`1800x2880`** (تنظیم `2880x1800` باعث بهم‌ریختگی و مورب شدن متن‌ها می‌شود).
- **محل باینری‌ها:** `uefi-zizhan` درایورهای DXE را از ساب‌ماژول `Binaries/` (`Project-Silicium/Device-Binaries`) و با نام‌های **`PmicDxeLa.efi`** و **`SPMIDxe.efi`** می‌خواند.

---

### قدم‌های بعدی برای ادامه‌دهندگان
1. **رفع کرش `PmicDxe` / `SPMI` (`FAR 0x0C717008`):**
   - بررسی تفاوت‌های `ClockDxe`، `CmdDbDxe`، `RpmhDxe` یا دسترسی‌های `TZ/XPU` روی `liuqin`. با فعال شدن `PmicDxe`، پروتکل `PmicGpioProtocol` هم فعال شده و **دکمه‌های فیزیکی** کار خواهند کرد.
2. **ساخت پکیج اختصاصی `liuqinPkg`:**
   - جداسازی کامل `liuqin` از `zizhanPkg` و استفاده از باینری‌ها و DTB واقعی `liuqin` (از پروژه `xiaomipad-6pro-mainline`).
3. **اصلاح جهت تصویر و منوی بوت:**
   - چرخش ۱۸۰ درجه‌ای تصویر و جایگزینی/تنظیم `UniXNU` با منوی استاندارد `UiApp` / `BootManagerMenuApp`.
4. **اضافه کردن جداول ACPI:**
   - تبدیل Device Tree تبلت `liuqin` به جداول ACPI (DSDT/SSDT/MADT/GTDT) برای تست بوت ویندوز ۱۱ ARM و لینوکس.