<a id="english"></a>

# Arabic Language Pack for Reims-Go (`community.lang.ar-sa`)

Complete community Arabic (`ar-SA`) localization pack for **Reims-Go**, covering the desktop UI, all built-in plugins and their settings fields, VM creation wizard, settings, system tray, Windows install guide, and CLI.

- **Plugin ID:** `community.lang.ar-sa`
- **Version:** `1.1.2`
- **Compatibility:** `Reims-Go v0.2.12` (`pluginApi: ^1.0.0`)
- **Tier:** Declarative `L1` locale pack (JSON only, no executables)
- **Coverage:** `1629 / 1629` keys (`100%`) + all built-in plugins & internal settings fields localized
- **License:** Apache-2.0
- **Publisher:** Eng-Novel

## Installation

### In-App
1. Download `community.lang.ar-sa-1.1.2.zip` from **Releases**.
2. Open **Reims-Go** and go to the **Plugins** page.
3. Click **Import plugin** and select the ZIP archive.
4. Enable the plugin and switch the app language to **العربية**.

### CLI (PowerShell)
```powershell
.\reims-go.exe plugin install ".\community.lang.ar-sa-1.1.2.zip" | Out-Host
```

## Release Verification
- **SHA-256 (`community.lang.ar-sa-1.1.2.zip`):**
  `3a068974f0d5d39524187ba8458a8b87a0ee4620e3486c5b4a06502035743ae9`
- **Size:** `50,125` bytes

## Changelog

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

حزمة لغة عربية مجتمعية كاملة لتطبيق **Reims-Go**، تغطي واجهة التطبيق، وجميع الإضافات المضمّنة وحقول إعداداتها، ومعالج إنشاء الأجهزة الافتراضية، والإعدادات، وشريط النظام، ودليل التثبيت على Windows، وأوامر الطرفية (CLI).

- **معرّف الحزمة (ID):** `community.lang.ar-sa`
- **الإصدار الحالي:** `1.1.2`
- **التوافق:** `Reims-Go v0.2.12` (`pluginApi: ^1.0.0`)
- **النوع والمستوى:** حزمة لغة تصريحية (`L1` — ملفات JSON فقط دون أي ملفات تنفيذية)
- **التغطية:** `1629 / 1629` مفتاحًا (`100%`) + ترجمة جميع الإضافات المضمّنة وإعداداتها الداخلية
- **الرخصة:** Apache-2.0
- **الناشر:** Eng-Novel

## التثبيت

### من داخل التطبيق
1. نزّل ملف `community.lang.ar-sa-1.1.2.zip` من صفحة **Releases**.
2. افتح **Reims-Go** وانتقل إلى صفحة **الإضافات (Plugins)**.
3. اختر **استيراد إضافة (Import)** وحدد ملف الـ ZIP.
4. فعّل الحزمة واختر **العربية** من إعدادات اللغة.

### عبر سطر الأوامر (PowerShell)
```powershell
.\reims-go.exe plugin install ".\community.lang.ar-sa-1.1.2.zip" | Out-Host
```

## التحقق من سلامة الحزمة
- **SHA-256 (`community.lang.ar-sa-1.1.2.zip`):**
  `3a068974f0d5d39524187ba8458a8b87a0ee4620e3486c5b4a06502035743ae9`
- **الحجم:** `50,125` بايت

## سجل التغييرات (Changelog)

### v1.1.2 (2026-12-03)
- ترجمة **جميع القوائم الفرعية وحقول الإعدادات والأوصاف الداخلية** للإضافات المضمّنة عبر `pluginOverrides` (`دعم أجهزة macOS الافتراضية`، `مسرّع التنزيل المتعدد`، `مشاركة الحافظة`، `جسر Guest Tools`، `نسخ macOS`، و`نوافذ تطبيقات macOS`).

### v1.1.1 (2026-12-03)
- ترجمة أسماء وأوصاف جميع الإضافات المضمّنة العشر في `plugin.json`.
- مراجعة شاملة للأزرار وعناوين الواجهة في `core` و`settings` و`vm` وإصلاح الترجمات الحرفية المتبقية (`فتح`، `عرض`، `قناة التحديث`، `نسخ الأنظمة`، `قيد التشغيل`، `الطرفية`، `تفاصيل التخزين`، `ملف Vulkan ICD`، `تطبيق الآن`).

### v1.1.0 (2026-12-03)
- إكمال التغطية الكاملة لمفاتيح إصدار `Reims-Go v0.2.12` بنسبة `100%` (`1629/1629` مفتاحًا) عبر جميع الملفات السبعة.
- تصحيح أوامر سطر الأوامر (`cli.usage.*`) ومعجم مصطلحات macOS ومعالج الإعداد وتوحيد المصطلحات.

### v1.0.0
- الإصدار المجتمعي الأولي لحزمة اللغة العربية.

---
