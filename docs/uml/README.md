# طراحی PR Guardian | نسخه اولیه ۰.۱ (بازبینی‌شده)

[سند مبنا](../../SRS_README.md) · SRS-PRG-1.0، Draft for Review، نسخه هدف MVP 1.0. نام کلاس‌ها، متدها، نوع داده‌ها و نحوهٔ تفکیک سرویس‌ها پیشنهادی‌اند و هنوز پیاده‌سازی نشده‌اند. مدل فقط بر اساس نیازمندی‌های سند مبنا تهیه شده است.
برای بازتولید از ریشه مخزن با PlantUML 1.2025.4 و Graphviz دستور `plantuml -tsvg docs/uml/*/*.puml` را اجرا کنید. [راهنمای نمودارها](uml_help.md)

## 01-use-case

نمودار | مبنا | فایل
---|---|---
[UC-01 · Overview](01-use-case/UC-01.svg) | 4.1-4.3 / FR-1.1 / FR-8.1-8.5 | [PlantUML](01-use-case/UC-01.puml)
[UC-02 · Developer](01-use-case/UC-02.svg) | UR-1.1-UR-1.10 / A-8 / BR-8 | [PlantUML](01-use-case/UC-02.puml)
[UC-03 · Code reviewer](01-use-case/UC-03.svg) | UR-2.1-UR-2.4 / BR-5 | [PlantUML](01-use-case/UC-03.puml)
[UC-04 · Repository maintainer](01-use-case/UC-04.svg) | UR-3.1-UR-3.3 / FR-8.1-FR-8.5 | [PlantUML](01-use-case/UC-04.puml)
[UC-05 · Automatic analysis](01-use-case/UC-05.svg) | FR-1.x-FR-8.x / BR-1-BR-10 | [PlantUML](01-use-case/UC-05.puml)

## 02-class

نمودار | مبنا | فایل
---|---|---
[CD-01 · PR and analysis context](02-class/CD-01.svg) | FR-1.2-FR-1.7 / BR-1-BR-3 / BR-10 | [PlantUML](02-class/CD-01.puml)
[CD-02 · Findings and reports](02-class/CD-02.svg) | FR-2.4 / FR-5.x-FR-7.x / BR-4-BR-7 | [PlantUML](02-class/CD-02.puml)
[CD-03 · Orchestration and reporting services](02-class/CD-03.svg) | FR-1.x / FR-5.x-FR-8.x / NFR-M1-M3 | [PlantUML](02-class/CD-03.puml)
[CD-04 · Analyzer implementations](02-class/CD-04.svg) | FR-2.x-FR-4.x / BR-9-BR-10 / NFR-M1-M3 | [PlantUML](02-class/CD-04.puml)

## 03-sequence

نمودار | مبنا | فایل
---|---|---
[SD-01 · Automatic PR analysis](03-sequence/SD-01.svg) | FR-1.x / FR-5.x / BR-3 / BR-6 / NFR-R1-R3 | [PlantUML](03-sequence/SD-01.puml)
[SD-02 · Ruff quality analysis](03-sequence/SD-02.svg) | FR-2.1-FR-2.5 / NFR-R1-R2 | [PlantUML](03-sequence/SD-02.puml)
[SD-03 · Signature and docstring analysis](03-sequence/SD-03.svg) | FR-3.1-FR-3.11 / BR-10 / NFR-R2 | [PlantUML](03-sequence/SD-03.puml)
[SD-04 · README example analysis](03-sequence/SD-04.svg) | FR-4.1-FR-4.7 / BR-9-BR-10 | [PlantUML](03-sequence/SD-04.puml)
[SD-05 · AI, report and GitHub delivery](03-sequence/SD-05.svg) | FR-6.x-FR-8.x / BR-5-BR-9 / NFR-R3-R4 | [PlantUML](03-sequence/SD-05.puml)

## 04-activity

نمودار | مبنا | فایل
---|---|---
[AD-01 · Analysis workflow](04-activity/AD-01.svg) | FR-1.x / FR-5.x-FR-8.x / BR-3-BR-10 / NFR-R1-R4 | [PlantUML](04-activity/AD-01.puml)
[AD-02 · Docstring parameter checks](04-activity/AD-02.svg) | FR-3.1-FR-3.11 / BR-10 | [PlantUML](04-activity/AD-02.puml)
[AD-03 · README checks](04-activity/AD-03.svg) | FR-4.1-FR-4.7 / BR-9-BR-10 | [PlantUML](04-activity/AD-03.puml)

## 06-component

نمودار | مبنا | فایل
---|---|---
[CO-01 · Components](06-component/CO-01.svg) | C-1-C-10 / FR-1.x-FR-8.x / NFR-M1-M3 | [PlantUML](06-component/CO-01.puml)

## قراردادهای طراحی اولیه

- `AnalysisRun` در CD-01، CD-02 و CD-03 یک کلاس واحد است که برای خوانایی در نماهای مختلف تکرار شده است. کلاس‌های داده‌ای در CD-03 و CD-04 نیز نمایش کوتاه‌شدهٔ همان کلاس‌ها هستند. `PullRequestSnapshot` اطلاعات PR را در همان اجرا ثابت نگه می‌دارد؛ خود PR خارجی تحت مالکیت آن نیست. `SourceSnapshot` نمای فقط‌خوان یک commit است. دو نمونهٔ base و head ممکن است commit یکسان داشته باشند.
- `FindingCandidate` دادهٔ استانداردشدهٔ ماژول پیش از اختصاص شناسهٔ نهایی است. در صورت تجمیع موارد تکراری، یک یا چند نامزد به یک Finding نهایی مرتبط می‌شوند. هر نامزد به حداکثر یک Finding نهایی تعلق دارد؛ نامزد حذف‌شده می‌تواند هیچ Finding نهایی نداشته باشد. همهٔ ارتباط‌ها در همان AnalysisRun هستند. شناسهٔ Finding در یک اجرا یکتاست. گزارش و توصیهٔ AI مرجع یافته‌ها هستند، نه مالک دوم.
- نام وضعیت‌ها پیشنهادی‌اند: AnalysisStatus (RUNNING, COMPLETED, PARTIAL, FAILED)، ModuleStatus (SUCCESS, PARTIAL, FAILED, SKIPPED)، AIStatus (NOT_RUN, DISABLED, SUCCESS, FAILED)، DeliveryStatus (PENDING, PUBLISHED, FAILED). COMPLETED بدون ورودی قابل اعمال به معنای پایان موفق پردازش است، نه تحلیل موفق فایل پشتیبانی‌نشده. شکست اختیاری AI یا خلاصهٔ PR به‌تنهایی شکست تحلیل استاتیک نیست؛ خطای تولید یا تحویل گزارش جداگانه ثبت می‌شود.
- `PREvent` دادهٔ رویداد GitHub، `AST` ساختار AST پایتون، `Definition` و `Signature` نمایش ساختارهای استخراج‌شده، `RuffOutput` و `RuffIssue` دادهٔ ابزار Ruff و `CodeBlock` دادهٔ قطعه‌کد Markdown هستند. این نوع‌ها جزئیات طراحی پیشنهادی‌اند؛ Severity، الگوهای دقیق Docstring/README و سیاست حذف موارد تکراری هنوز نیازمند تصمیم در طراحی تفصیلی‌اند.
- مطابق C-9، BR-9 و NFR-S3، دادهٔ مخزن فقط به‌صورت استاتیک بررسی می‌شود؛ فایل Python یا قطعه‌کد README اجرا نمی‌شود. اطلاعات حساس نباید وارد کد یا گزارش شوند، مجوزهای GitHub باید حداقلی باشند و دادهٔ AI تابع تنظیمات و سیاست حریم خصوصی است (NFR-S1-S4). AI خروجی مشورتی دارد و هیچ اصلاح خودکاری انجام نمی‌شود.
- قواعد دقیق، معیارهای پذیرش عملکرد و تست‌های NFR-P / NFR-T / NFR-U در مرحله پیاده‌سازی و ارزیابی نهایی خواهند شد. صرف رسم نمودار به معنی پیاده‌سازی یا تأیید این نیازمندی‌ها نیست.

## یادداشت بازبینی

نسخه اولیه حفظ شده است؛ در این بازبینی تنها دقت مدل، مسیرهای شرطی و خطا، روابط کلاس‌ها، تفکیک یافته‌های تحلیلی و خروجی AI و قالب نمودارها اصلاح شده‌اند. هیچ قابلیت جدید، معماری سنگین، تحلیل وابستگی کامل، استقرار مستقل یا پایگاه داده به دامنه SRS اضافه نشده است.
