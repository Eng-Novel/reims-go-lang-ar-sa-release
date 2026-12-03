<a id="english"></a>

# Arabic Language Pack for Reims-Go (`community.lang.ar-sa`)

Complete community Arabic (`ar-SA`) localization pack for **Reims-Go**, covering the desktop UI, all built-in plugins and current Market plugins with their settings fields, VM creation wizard, settings, system tray, Windows install guide, and CLI.

- **Plugin ID:** `community.lang.ar-sa`
- **Version:** `1.1.4`
- **Compatibility:** `Reims-Go v0.2.12` (`pluginApi: ^1.0.0`)
- **Tier:** Declarative `L1` locale pack (JSON only, no executables)
- **Coverage:** `1629 / 1629` keys (`100%`) + all built-in & current Market plugins localized via `pluginOverrides`
- **License:** Apache-2.0
- **Publisher:** Eng-Novel

## Installation

### In-App
1. Download `community.lang.ar-sa-1.1.4.zip` from **Releases**.
2. Open **Reims-Go** and go to the **Plugins** page.
3. Click **Import plugin** and select the ZIP archive.
4. Enable the plugin and switch the app language to **العربية**.

### CLI (PowerShell)
```powershell
.\reims-go.exe plugin install ".\community.lang.ar-sa-1.1.4.zip" | Out-Host
```

## Release Verification
- **SHA-256 (`community.lang.ar-sa-1.1.4.zip`):**
  `db58f2c3a820b9bc20665f02f3f4d72b067cfaddffb849b9d17c60e95899f883`
- **Size:** `50,207` bytes

## Changelog

### v1.1.4 (2026-12-03)
- Fixed Win32 GDI mid-word Arabic breaks and mixed-script RTL ordering in the Windows Install Guide overlay by adding explicit line breaks (`\n`) and per-line Unicode RTL embeddings (`RLE`/`PDF`) across all `guide.*` strings.
- Kept English menu paths (`Utilities › Terminal` and `Applications › Utilities › Terminal`) explicitly visible on dedicated lines for easier navigation in macOS Recovery.

### v1.1.3 (2026-12-03)
- Polished all Windows Install Guide (`guide.*`) and System Tray (`tray.*`) strings, added `pluginOverrides` for current Market plugins, and renamed `sidebarInstallers` to **`تنزيل أنظمة macOS`**.

### v1.1.2 (2026-12-03)
- Localized all internal settings schemas, field titles, descriptions, VM cards, and commands for built-in plugins via `pluginOverrides`.

### v1.1.1 (2026-12-03)
- Localized all built-in plugin names and descriptions in `plugin.json` and polished core/settings/vm labels.

### v1.1.0 (2026-12-03)
- Achieved `100%` key coverage (`1629/1629`) for `Reims-Go v0.2.12` across all 7 locale domains.

### v1.0.0
- Initial community Arabic language pack release.

## License
Licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).

---

# حزمة اللغة العربية لـ Reims-Go (`community.lang.ar-sa`)

[English](#english) · **العربية**

حزمة لغة عربية مجتمعية كاملة لتطبيق **Reims-Go**، تغطي واجهة التطبيق، وجميع الإضافات المضمّنة وإضافات السوق الحالية وإعداداتها الداخلية، ومعالج إنشاء الأجهزة الافتراضية، والإعدادات، وشريط النظام، ودليل التثبيت على Windows، وأوامر الطرفية (CLI).

- **معرّف الحزمة (ID):** `community.lang.ar-sa`
- **الإصدار الحالي:** `1.1.4`
- **التوافق:** `Reims-Go v0.2.12` (`pluginApi: ^1.0.0`)
- **النوع والمستوى:** حزمة لغة تصريحية (`L1` — ملفات JSON فقط دون أي ملفات تنفيذية)
- **التغطية:** `1629 / 1629` مفتاحًا (`100%`) + ترجمة جميع الإضافات المضمّنة وإضافات السوق الحالية (`pluginOverrides`)
- **الرخصة:** Apache-2.0
- **الناشر:** Eng-Novel

## التثبيت

### من داخل التطبيق
1. نزّل ملف `community.lang.ar-sa-1.1.4.zip` من صفحة **Releases**.
2. افتح **Reims-Go** وانتقل إلى صفحة **الإضافات (Plugins)**.
3. اختر **استيراد إضافة (Import)** وحدد ملف الـ ZIP.
4. فعّل الحزمة واختر **العربية** من إعدادات اللغة.

### عبر سطر الأوامر (PowerShell)
```powershell
.\reims-go.exe plugin install ".\community.lang.ar-sa-1.1.4.zip" | Out-Host
```

## التحقق من سلامة الحزمة
- **SHA-256 (`community.lang.ar-sa-1.1.4.zip`):**
  `db58f2c3a820b9bc20665f02f3f4d72b067cfaddffb849b9d17c60e95899f883`
- **الحجم:** `50,207` بايت

## سجل التغييرات (Changelog)

### v1.1.4 (2026-12-03)
- **حل جذري للالتفاف والاتجاه (RTL) في نافذة دليل التثبيت على Windows:** تقسيم جميع نصوص دليل التثبيت (`guide.*`) بأسطر صريحة (`\n`) مضبوطة العرض لتفادي تقطّع الكلمات العربية داخل محرك Win32 GDI، مع تغليف كل سطر بمحارف التحكم بالاتجاه (`RLE`/`PDF`) لمنع انقلاب ترتيب الكلمات الإنجليزية داخل الجمل العربية.
- إبقاء مسار القائمة الإنجليزي (`Utilities › Terminal` و`Applications › Utilities › Terminal`) واضحًا بسطر مستقل مع `(Terminal)` في العنوان لتسهيل العثور عليه في بيئة استرداد macOS.

### v1.1.3 (2026-12-03)
- إصلاح شامل لنصوص **دليل التثبيت على Windows** (`guide.*`) و**قائمة شريط النظام** (`tray.*`) في `native.json`.
- إضافة ترجمات `pluginOverrides` لإضافات السوق الحالية (`خدمة MCP`، `استوديو الخلفيات`، و`حزم اللغات الصينية التقليدية والكورية والإسبانية`).
- اعتماد المصطلح الأوضح **`تنزيل أنظمة macOS`** بدلًا من `نسخ الأنظمة` في الشريط الجانبي وإعدادات مصادر التنزيل.

### v1.1.2 (2026-12-03)
- ترجمة **جميع القوائم الفرعية وحقول الإعدادات والأوصاف الداخلية** للإضافات المضمّنة عبر `pluginOverrides`.

### v1.1.1 (2026-12-03)
- ترجمة أسماء وأوصاف جميع الإضافات المضمّنة في `plugin.json` ومراجعة شاملة لأزرار وعناوين الواجهة.

### v1.1.0 (2026-12-03)
- إكمال التغطية الكاملة لمفاتيح إصدار `Reims-Go v0.2.12` بنسبة `100%` (`1629/1629` مفتاحًا) عبر جميع الملفات السبعة.

### v1.0.0
- الإصدار المجتمعي الأولي لحزمة اللغة العربية.

---
