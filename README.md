# AFRF Cashbook Lite

Free, offline income and expense tracker for Windows 11 (x64). Keep cash, bank and petty cash accounts in one ledger, track cheques and upcoming bills, and compare balances by currency. No sign-in or bank connection is required.

**[Install free from Microsoft Store](https://apps.microsoft.com/detail/9P256QR4DXKQ)** · [Portable ZIP](#github-zip) · [Watch the earlier demo](https://youtu.be/v4RI3hX917w) · [💖 Sponsor my work](https://github.com/sponsors/afrfuniverse)

[Türkçe](#türkçe) · [فارسی](#فارسی) · [العربية](#العربية) · [Русский](#русский)

[Privacy policy](PRIVACY.md#english) · [Gizlilik](PRIVACY.md#türkçe) · [حریم خصوصی](PRIVACY.md#فارسی) · [الخصوصية](PRIVACY.md#العربية) · [Конфиденциальность](PRIVACY.md#русский) · [Report a problem](https://github.com/afrfuniverse/afrf-cashbook-lite/issues/new/choose)

![English ledger showing income, expenses and balances for fictional accounts](screenshots/ledger-060-en.png)

## New in 0.6.0

The Store and GitHub update independently. This guide covers 0.6.0.

- **Due center** tracks incoming and outgoing cheques, recurring income and expenses, overdue items and payment history. A due date never moves money or changes your balance.
- **Reminders** can show one generic Windows notification per alert day. You choose the hour and how early to be reminded.
- **Compare months** shows six full months of income, expenses and net flow for one currency, ending with the selected end month. Internal transfers are excluded.
- Choose English, Türkçe, فارسی, العربية or Русский. Persian and Arabic use right-to-left layouts. Set **Auto**, **Solar Hijri** or **Gregorian** independently of the display language.
- Start with 27 currencies, including IRR, RUB, AED, SAR, IQD and KWD. **Add currency** lets you define your own code and decimal places. Upgrading keeps existing balances and precision, including custom codes that have become built-in currencies.

## Quick start

1. Review the local storage prompt. Use the language and calendar selectors at the bottom of the window. **Auto** uses Solar Hijri for Persian and Gregorian for the other four languages.
2. Select **New entry**, choose **Cash in** or **Cash out**, and enter the account, date, positive amount, currency and category. Save and check the balance for that currency.
3. For an outstanding cheque, choose **Due center → New cheque**. Enter the bank name, cheque number, direction, account, amount, currency, category, issue date and due date. Use account nicknames. Never enter banking credentials, full bank account or card numbers, PINs or passwords.
4. Once the cheque clears, select **Settle cheque**, check the actual transaction date and confirm. This creates one linked entry. You cannot edit, archive or repeat it separately. **Mark returned** and **Cancel cheque** leave the balance unchanged. Recording a separate manual entry for the same payment would count it twice.
5. For regular income or bills, choose **New schedule** in the **Due center**. Enter the payment details and first due date. Pick a weekly, monthly or yearly interval and an optional end date. Monthly and yearly schedules keep the calendar selected when you created them. On or after each due date, choose **Record occurrence** and confirm the actual transaction once. Each confirmation advances one occurrence, even if several are overdue. **Stop schedule** ends future occurrences.
6. Use **Back up** to save a portable copy outside the app folder. Choose a password of at least 12 characters. Keep it safe, as you need it to restore the file.

## Optional Windows reminders

Open **Reminders**, enable **Show Windows notifications**, choose a local hour and **Days in advance** (0–30), then save. Zero means the due date only. **Test notification** sends a sample. **Snooze** changes the reminder without changing the due date.

| Edition | When alerts work |
| --- | --- |
| Microsoft Store | Windows can show scheduled alerts after you close Cashbook. The app schedules up to 64 upcoming alert dates. Reopen it periodically and after changing time zones to refresh the schedule. |
| Portable ZIP | Keep Cashbook running at the selected time. Alerts are not scheduled after exit. |

Windows settings, sleep or a missed time can affect delivery. Check overdue items in **Due center**. The notification shows a generic message, without amounts, names or cheque numbers. Windows may display it on the lock screen. Turn reminders off in the same dialog.

## Download for Windows

### Microsoft Store

Install [AFRF Cashbook Lite free from the Microsoft Store](https://apps.microsoft.com/detail/9P256QR4DXKQ) on Windows 11 x64. The Store delivers updates automatically when app updates are enabled.

### GitHub ZIP

**[Download Cashbook Lite 0.6.0 for Windows x64](https://github.com/afrfuniverse/afrf-cashbook-lite/releases/download/v0.6.0/AFRF-Cashbook-Lite-0.6.0-win-x64.zip)** · [SHA-256 checksum](https://github.com/afrfuniverse/afrf-cashbook-lite/releases/download/v0.6.0/AFRF-Cashbook-Lite-0.6.0-win-x64.zip.sha256) · [Release notes](https://github.com/afrfuniverse/afrf-cashbook-lite/releases/tag/v0.6.0)

**Upgrading?** Back up your ledger outside the app folder before opening the new version. See [upgrading and restoring](#upgrading-backups-and-privacy).

Extract all files to a folder and open **AFRF.Cashbook.Lite.exe**. This build runs directly from that folder. The GitHub executable is unsigned. Read the [software license](LICENSE.txt) included with the portable build.

## Screenshots

All examples use fictional accounts. Select an image for a larger view.

| Vade merkezi · Türkçe | تعديل بيانات شيك · العربية |
| --- | --- |
| [![Bekleyen çekler ve ödemeler](screenshots/due-060-tr.png)](screenshots/due-060-tr.png) | [![تعديل بيانات شيك](screenshots/cheque-060-ar.png)](screenshots/cheque-060-ar.png) |
| **مقایسه ماه‌ها · فارسی** | **Кассовая книга · Русский** |
| [![گردش نقدی شش ماه](screenshots/compare-060-fa.png)](screenshots/compare-060-fa.png) | [![Кассовая книга](screenshots/ledger-060-ru.png)](screenshots/ledger-060-ru.png) |

## Everyday tasks

- Record transfers between accounts in the same currency. Both balances change without inflating cash-in or cash-out totals.
- Choose **All currencies** to see a separate balance for each currency. Record the difference between cash counted and the book balance without changing transactions.
- Filter by contact, account, currency, category or date. Double-click an editable row to correct it. Archive or restore both sides of a transfer together.
- Select an eligible cash transaction and choose **Repeat as new entry** to copy it for today. Review the details before choosing **Save new entry**.
- Print receipts and filtered reports. Select Microsoft Print to PDF if available to save a PDF. Excel exports have one sheet per currency. **Balance change** shows signed movements for the selected account.

## Upgrading, backups and privacy

Before upgrading, resetting or uninstalling, save a password-protected copy outside the app folder. The app verifies an encrypted recovery copy before upgrading an older ledger. Use version 0.6.0 or later for the upgraded ledger. You can restore earlier supported backups in 0.6.0.

The Store and portable editions keep separate local ledgers. To switch editions, use **Back up** in the source and **Restore backup** in the destination. **Restoring replaces the destination ledger**, so back it up first. Cashbook keeps a recovery copy of the previous ledger.

Windows protects the ledger, available daily backups for the last 14 calendar days and recovery copies under your Windows account. Store reset or removal can delete this data. Excel exports and printouts are outside that protection. The local file `reminders-v1.json` contains only the on/off setting, hour and days in advance. These preferences stay outside ledger backups. See the [privacy policy](PRIVACY.md).

**About** links to [AFRF Universe](https://afrfuniverse.com/), [Instagram](https://www.instagram.com/afrfuniverse/), [YouTube](https://www.youtube.com/@afrfuniverse), [TikTok](https://www.tiktok.com/@afrfuniverse) and [GitHub](https://github.com/afrfuniverse). For support, use the profiles in **About** or [report a problem](https://github.com/afrfuniverse/afrf-cashbook-lite/issues/new/choose). Keep financial and personal information out of public reports.

## Türkçe

AFRF Cashbook Lite, Windows 11 (x64) için ücretsiz ve çevrimdışı bir kasa defteridir. Gelir ve giderlerinizi kaydedin, her para biriminin bakiyesini ayrı izleyin ve raporları Excel’e aktarın.

**[Microsoft Store’dan ücretsiz yükleyin](https://apps.microsoft.com/detail/9P256QR4DXKQ)** · [Taşınabilir 0.6.0 ZIP dosyası](https://github.com/afrfuniverse/afrf-cashbook-lite/releases/download/v0.6.0/AFRF-Cashbook-Lite-0.6.0-win-x64.zip) · [Yazılım lisansı](LICENSE.tr.txt)

ZIP dosyasını bir klasöre çıkarıp **AFRF.Cashbook.Lite.exe** dosyasını açın. Taşınabilir sürüm kurulum gerektirmez ve dijital olarak imzalanmamıştır.

### 0.6.0 sürümündeki yenilikler

- **Vade merkezi → Yeni çek** ile alınan ve verilen çekleri izleyin. Banka adını ve çek numarasını girin. Hesap veya kart numarası, PIN ya da parola yazmayın. Ödeme gerçekleşince **Çeki kapat** ile tarihi onaylayın. Oluşan kayıt ayrı olarak değiştirilemez veya arşivlenemez. Çeki karşılıksız olarak işaretlemek veya iptal etmek bakiyeyi değiştirmez.
- **Yeni plan** ile haftalık, aylık veya yıllık gelir ve giderleri takip edin. Her dönemi vadesinde veya sonrasında **İşlemi kaydet** ile ayrı ayrı onaylayın. Uygulama para göndermez ve kendiliğinden işlem kaydetmez.
- **Hatırlatıcılar** bölümünden isteğe bağlı Windows bildirimlerini açın. Yerel saati ve kaç gün önce uyarı istediğinizi seçin. Aynı günün uyarıları tek bildirimde birleşir. **Ertele** vade tarihini değiştirmez.
- Store sürümü en fazla 64 farklı bildirim tarihini Windows’a kaydeder. Uygulama kapalıyken de uyarı alabilirsiniz. Takvimi yenilemek için uygulamayı ara sıra açın. Taşınabilir sürümde yalnızca uygulama açıkken uyarı alırsınız. Windows ayarları bildirimleri engelleyebilir. Geciken ödemeleri **Vade merkezi** üzerinden kontrol edin.
- **Ayları karşılaştır** ile tek bir para biriminde altı aylık nakit akışını inceleyin. İç transferler toplamlara eklenmez.
- Türkçe, İngilizce, Farsça, Arapça ve Rusça arayüzlerden birini seçin. Miladi veya Hicri Şemsi takvim kullanın. Hazır para birimi sayısı 27’ye çıktı. Önceden eklediğiniz para birimleri, ondalık basamakları ve bakiyeleriniz korunur.

**Yükseltme ve yedekleme** · Önce **Yedekle** ile uygulama klasörü dışında en az 12 karakterli parolayla korunan bir kopya kaydedin. Uygulama eski defteri dönüştürmeden önce şifreli bir kurtarma kopyası oluşturup doğrular. Güncellenmiş defter için 0.6.0 veya üzeri gerekir. Store ve taşınabilir sürümler ayrı defterler kullanır. **Yedeği geri yükle** hedefteki defteri değiştirir. Önce hedef defteri de yedekleyin.

[Gizlilik politikası](PRIVACY.md#türkçe) · [Sorun bildir](https://github.com/afrfuniverse/afrf-cashbook-lite/issues/new/choose)

## فارسی

<div dir="rtl">

با این دفتر نقدی رایگان و آفلاین برای ویندوز ۱۱، درآمد و هزینه‌ها را ثبت کنید، ماندهٔ هر ارز را جدا ببینید و جریان نقدی شش ماه را مقایسه کنید. زبان فارسی و تقویم شمسی را از پایین پنجره انتخاب کنید.

- سررسید چک‌های دریافتی و پرداختی و هزینه‌های دوره‌ای را ثبت کنید. موجودی فقط پس از تأیید پرداخت یا دریافت تغییر می‌کند.
- یادآوری ویندوز اختیاری است. در نسخهٔ قابل حمل، برنامه باید هنگام یادآوری باز باشد.
- پیش از به‌روزرسانی، یک نسخهٔ پشتیبان با رمز حداقل ۱۲ کاراکتری بیرون از پوشهٔ برنامه ذخیره کنید. بازیابی، دفتر مقصد را جایگزین می‌کند.

[مایکروسافت استور](https://apps.microsoft.com/detail/9P256QR4DXKQ) · [نسخهٔ قابل حمل ۰٫۶٫۰](https://github.com/afrfuniverse/afrf-cashbook-lite/releases/download/v0.6.0/AFRF-Cashbook-Lite-0.6.0-win-x64.zip) · [حریم خصوصی](PRIVACY.md#فارسی)

</div>

## العربية

<div dir="rtl">

سجّل الإيرادات والمصروفات دون اتصال بالإنترنت على ويندوز 11. يعرض التطبيق رصيد كل عملة على حدة ويتيح مقارنة التدفقات النقدية على مدى ستة أشهر. يمكنك اختيار اللغة والتقويم من أسفل النافذة.

- تابع الشيكات الواردة والصادرة والدفعات المتكررة. يبقى الرصيد كما هو حتى تؤكد عملية الدفع أو التحصيل.
- تنبيهات ويندوز اختيارية. يجب أن تظل النسخة المحمولة مفتوحة عند موعد التنبيه.
- قبل التحديث، احفظ نسخة احتياطية خارج مجلد التطبيق بكلمة مرور لا تقل عن 12 حرفًا. تحل النسخة المستعادة محل الدفتر الحالي.

[متجر مايكروسوفت](https://apps.microsoft.com/detail/9P256QR4DXKQ) · [النسخة المحمولة 0.6.0](https://github.com/afrfuniverse/afrf-cashbook-lite/releases/download/v0.6.0/AFRF-Cashbook-Lite-0.6.0-win-x64.zip) · [الخصوصية](PRIVACY.md#العربية)

</div>

## Русский

Бесплатная кассовая книга для Windows 11 работает без интернета. Записывайте доходы и расходы, следите за остатками в каждой валюте и сравнивайте движение денег за шесть месяцев. Язык и календарь можно выбрать внизу окна.

- Отслеживайте сроки оплаты входящих и исходящих чеков и регулярных платежей. Баланс изменится только после подтверждения операции.
- Уведомления Windows можно включить по желанию. В момент напоминания портативная версия должна быть открыта.
- Перед обновлением сохраните резервную копию вне папки приложения. Задайте пароль длиной не менее 12 символов. При восстановлении текущая книга будет заменена.

[Microsoft Store](https://apps.microsoft.com/detail/9P256QR4DXKQ) · [Портативная версия 0.6.0](https://github.com/afrfuniverse/afrf-cashbook-lite/releases/download/v0.6.0/AFRF-Cashbook-Lite-0.6.0-win-x64.zip) · [Конфиденциальность](PRIVACY.md#русский)
