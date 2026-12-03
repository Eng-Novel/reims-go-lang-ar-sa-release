<a id="english"></a>

# Arabic Language Pack for Reims-Go (`community.lang.ar-sa`)

Complete community Arabic (`ar-SA`) localization pack for **Reims-Go**, covering the desktop UI, all built-in plugins and current Market plugins with their settings fields, VM creation wizard, settings, system tray, Windows install guide, and CLI.

- **Plugin ID:** `community.lang.ar-sa`
- **Version:** `1.1.3`
- **Compatibility:** `Reims-Go v0.2.12` (`pluginApi: ^1.0.0`)
- **Tier:** Declarative `L1` locale pack (JSON only, no executables)
- **Coverage:** `1629 / 1629` keys (`100%`) + all built-in & current Market plugins localized via `pluginOverrides`
- **License:** Apache-2.0
- **Publisher:** Eng-Novel

## Installation

### In-App
1. Download `community.lang.ar-sa-1.1.3.zip` from **Releases**.
2. Open **Reims-Go** and go to the **Plugins** page.
3. Click **Import plugin** and select the ZIP archive.
4. Enable the plugin and switch the app language to **العربية**.

### CLI (PowerShell)
```powershell
.\reims-go.exe plugin install ".\community.lang.ar-sa-1.1.3.zip" | Out-Host
```

## Release Verification
- **SHA-256 (`community.lang.ar-sa-1.1.3.zip`):**
  `8222ea4a4f14b335ccc7c4b72056b89ca3364f5911e412aaa55ffd78c47bb0e7`
- **Size:** `50,411` bytes

## Changelog

### v1.1.3 (2026-12-03)
- Polished all **Windows Install Guide** (`guide.*`) and **System Tray** (`tray.*`) strings in `native.json`, fixing literal and mixed-language machine translations.
- Added `pluginOverrides` translations for current Market plugins (`MCP Service`, `Wallpaper Studio`, and Traditional Chinese / Korean / Spanish language packs).
- Renamed `sidebarInstallers` / `installersTitle` to **`تنزيل الأنظمة`** for clearer navigation.

### v1.1.2 (2026-12-03)
- Localized all internal settings schemas, field titles, descriptions, VM cards, and commands for built-in plugins via `pluginOverrides`.

### v1.1.1 (2026-12-03)
- Localized all built-in plugin names and descriptions in `plugin.json`.
- Deep UI button/label audit across `core`, `settings`, and `vm` fixing remaining literal translations.

### v1.1.0 (2026-12-03)
- Achieved `100%` key coverage (`1629/1629`) for `Reims-Go v0.2.12` across all 7 locale domains.
- Fixed CLI help entries (`cli.usage.*`), macOS glossary, and wizard strings.

### v1.0.0
- Initial community Arabic language pack release.

## License
Licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).

---

# حزمة اللغة العربية لـ Reims-Go (`community.lang.ar-sa`)

[English](#english) · **العربية**

حزمة لغة عربية مجتمعية كاملة لتطبيق **Reims-Go**، تغطي واجهة التطبيق، وجميع الإضافات المضمّنة وإضافات السوق الحالية وإعداداتها الداخلية، ومعالج إنشاء الأجهزة الافتراضية، والإعدادات، وشريط النظام، ودليل التثبيت على Windows، وأوامر الطرفية (CLI).

- **معرّف الحزمة (ID):** `community.lang.ar-sa`
- **الإصدار الحالي:** `1.1.3`
- **التوافق:** `Reims-Go v0.2.12` (`pluginApi: ^1.0.0`)
- **النوع والمستوى:** حزمة لغة تصريحية (`L1` — ملفات JSON فقط دون أي ملفات تنفيذية)
- **التغطية:** `1629 / 1629` مفتاحًا (`100%`) + ترجمة جميع الإضافات المضمّنة وإضافات السوق الحالية (`pluginOverrides`)
- **الرخصة:** Apache-2.0
- **الناشر:** Eng-Novel

## التثبيت

### من داخل التطبيق
1. نزّل ملف `community.lang.ar-sa-1.1.3.zip` من صفحة **Releases**.
2. افتح **Reims-Go** وانتقل إلى صفحة **الإضافات (Plugins)**.
3. اختر **استيراد إضافة (Import)** وحدد ملف الـ ZIP.
4. فعّل الحزمة واختر **العربية** من إعدادات اللغة.

### عبر سطر الأوامر (PowerShell)
```powershell
.\reims-go.exe plugin install ".\community.lang.ar-sa-1.1.3.zip" | Out-Host
```

## التحقق من سلامة الحزمة
- **SHA-256 (`community.lang.ar-sa-1.1.3.zip`):**
  `8222ea4a4f14b335ccc7c4b72056b89ca3364f5911e412aaa55ffd78c47bb0e7`
- **الحجم:** `50,411` بايت

## سجل التغييرات (Changelog)

### v1.1.3 (2026-12-03)
- إصلاح شامل لنصوص **دليل التثبيت على Windows** (`guide.*`) و**قائمة شريط النظام** (`tray.*`) في `native.json` (مثل: `إخفاء` بدلًا من `يخفي`، `رجوع` بدلًا من `خلف`، `افتح الوحدة الطرفية في الاسترداد` بدلًا من `افتح محطة الاسترداد`، `اضغط Return في الوحدة الطرفية`، `إيقاف التشغيل` بدلًا من `إيقاف وأسفل`، `قيد التشغيل` بدلًا من `جري`، وإصلاح جميع النصوص المختلطة غير المكتملة).
- إضافة ترجمات `pluginOverrides` لإضافات السوق الحالية (`خدمة MCP`، `استوديو الخلفيات`، و`حزم اللغات الصينية التقليدية والكورية والإسبانية`).
- اعتماد المصطلح الأوضح **`تنزيل الأنظمة`** بدلًا من `نسخ الأنظمة` في الشريط الجانبي وإعدادات مصادر التنزيل.

### v1.1.2 (2026-12-03)
- ترجمة **جميع القوائم الفرعية وحقول الإعدادات والأوصاف الداخلية** للإضافات المضمّنة عبر `pluginOverrides` (`دعم أجهزة macOS الافتراضية`، `مسرّع التنزيل المتعدد`، `مشاركة الحافظة`، `جسر Guest Tools`، `نسخ macOS`، و`نوافذ تطبيقات macOS`).

### v1.1.1 (2026-12-03)
- ترجمة أسماء وأوصاف جميع الإضافات المضمّنة العشر في `plugin.json`.
- مراجعة شاملة للأزرار وعناوين الواجهة في `core` و`settings` و`vm` وإصلاح الترجمات الحرفية المتبقية (`فتح`، `عرض`، `قناة التحديث`، `قيد التشغيل`، `الطرفية`، `تفاصيل التخزين`، `ملف Vulkan ICD`، `تطبيق الآن`).

### v1.1.0 (2026-12-03)
- إكمال التغطية الكاملة لمفاتيح إصدار `Reims-Go v0.2.12` بنسبة `100%` (`1629/1629` مفتاحًا) عبر جميع الملفات السبعة.
- تصحيح أوامر سطر الأوامر (`cli.usage.*`) ومعجم مصطلحات macOS ومعالج الإعداد وتوحيد المصطلحات.

### v1.0.0
- الإصدار المجتمعي الأولي لحزمة اللغة العربية.

---
