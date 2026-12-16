# گزارش آزمون معماری ScreenLog

تست‌ها در `ArchitectureTest.java` با JUnit 5 اجرا می‌شوند. ArchUnit بایت‌کد کلاس‌های اصلی پکیج `com.example.screenlog` را یک بار وارد می‌کند. کلاس‌های تست از ورودی ArchUnit کنار گذاشته می‌شوند.

| تست | قاعده و هدف | مورد نقض در کد اولیه | اصلاح |
| --- | --- | --- | --- |
| `layeredArchitectureIsRespected` | جهت وابستگی‌ها بین چهار لایه را کنترل می‌کند. کنترلر می‌تواند به سرویس و دامنه وابسته باشد، سرویس به مخزن و دامنه، و مخزن به دامنه. دامنه به هیچ‌یک از سه لایهٔ دیگر وابسته نیست. | `CatalogController` نوع `MediaTitleRepository` را در فیلد و سازنده به کار می‌برد و `findAll()` را مستقیم فراخوانی می‌کند. | دریافت تعداد کل عناوین به `CatalogService.getCatalogSize()` سپرده شد. مقدار `catalogSize` در مدل همچنان تعداد کل عناوین را نشان می‌دهد. |
| `repositoryClassesHaveConsistentNames` | نام سادهٔ نوع‌های پکیج `repository` باید به `Repository` ختم شود تا محل و نقش آن‌ها از روی نام مشخص باشد. | نام `InMemoryMediaTitleStore` به `Store` ختم می‌شود. | فایل، کلاس و سازنده به `InMemoryMediaTitleRepository` تغییر نام پیدا کردند. قرارداد `MediaTitleRepository` و پیاده‌سازی آن حفظ شدند. |
| `mvcControllersLiveInTheControllerPackage` | کلاس‌های دارای `@Controller` یا `@RestController` باید در `web.controller` قرار بگیرند تا اجزای وب در لایهٔ کنترلر باشند. | `CatalogMetricsController` با `@RestController` در پکیج `service` قرار داشت. | فایل و تعریف پکیج به `web.controller` منتقل شدند. مسیر `GET /api/internal/catalog-size` حفظ شد. |
| `servicesDoNotUseFieldInjection` | فیلدهای کلاس‌های پکیج `service` باید بدون `@Autowired` باشند. دریافت وابستگی از سازنده اجازه می‌دهد آن را هنگام ساخت شیء مشخص کنیم. | فیلد `FeaturedTitlesService.mediaTitleRepository` با `@Autowired` تزریق می‌شد. | وابستگی از طریق سازنده دریافت می‌شود و در فیلد `final` قرار می‌گیرد. |

## نتیجهٔ اجرا

- اجرای اولیه با `.\mvnw.cmd test` روی کد اصلی کامیت `fb95734` چهار تست و چهار شکست ثبت کرد. ArchUnit برای تست لایه‌ها سه وابستگی از `CatalogController` به `MediaTitleRepository` گزارش داد و هر یک از سه تست دیگر یک مورد نقض گزارش کرد. این اجرا با JUnit 6.1.3، پیش‌فرض پیکربندی اولیهٔ Spring Boot، انجام شد.
- اجرای نهایی با `.\mvnw.cmd -B -ntp clean test` چهار تست موفق، صفر شکست، صفر خطای اجرایی و صفر تست ردشده ثبت کرد. در `pom.xml` نسخهٔ JUnit Jupiter روی 5.14.5 تنظیم شد تا اجرای نهایی مطابق صورت تمرین با JUnit 5 انجام شود.
- در اجرای محلی برنامه، جست‌وجوی `Arrival` در `/catalog?q=Arrival` نتیجه داد، `/api/titles/arrival` جزئیات همان عنوان را برگرداند و `/api/internal/catalog-size` مقدار ۱۴ را برگرداند.
