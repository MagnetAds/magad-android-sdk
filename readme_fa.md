<div dir="rtl">

# راهنمای یکپارچه‌سازی MagnetAd SDK در اندروید (ویژه ناشران)

این سند، راهنمای گام‌به‌گام استفاده از پکیج تبلیغاتی **MagnetAd** در پروژه‌های **اندروید (Kotlin/Java)** برای نمایش آگهی **تمام‌صفحه (Interstitial)** ، **جایزه‌دار (Rewarded)** و **بنر تطبیقی** است.

[راهنمای انگلیسی](readme.md) · [پرامپت یکپارچه‌سازی با هوش مصنوعی](ai_integration_prompt.md)

---

## فهرست

1. [معرفی کوتاه](#۱-معرفی-کوتاه)
2. [پیش‌نیازها](#۲-پیشنیازها)
3. [گام ۱ — افزودن پکیج (فایل AAR)](#گام-۱--افزودن-پکیج-فایل-aar)
4. [گام ۲ — تنظیمات مانیفست و پروگارد](#گام-۲--تنظیمات-مانیفست-و-پروگارد)
5. [گام ۳ — دریافت شناسه‌ها (App Id و Placement Id)](#گام-۳--دریافت-شناسهها)
6. [گام ۴ — راه‌اندازی SDK](#گام-۴--راهاندازی-sdk)
7. [گام ۵ — بارگذاری و نمایش آگهی](#گام-۵--بارگذاری-و-نمایش-آگهی)
8. [گام ۶ — رویدادها (AdListener)](#گام-۶--رویدادها-adlistener-و-نتیجهٔ-بارگذاری-adloadresult)
9. [گام ۷ — آگهی ویدیویی و جایزه‌دار](#گام-۷--آگهی-ویدیویی-و-جایزهدار)
10. [کنترل صدای ویدیو](#کنترل-صدای-ویدیو)
11. [استفاده همزمان از چند جایگاه](#استفاده-همزمان-از-چند-جایگاه)
12. [بنر تطبیقی](#بنر-تطبیقی)
13. [مرجع کامل API](#مرجع-کامل-api)
14. [کدهای خطا](#کدهای-خطا)
15. [عیب‌یابی مشکلات رایج](#عیبیابی-مشکلات-رایج)
16. [محدودیت‌ها](#محدودیتها)

---

## ۱. معرفی کوتاه

- نوع آگهی: **تمام‌صفحه (Interstitial)** و **جایزه‌دار (Rewarded)**، با محتوای تصویری، ویدیویی یا HTML5، و **بنر تطبیقی**. HTML5 فقط برای آگهی بینابینی است و جایزه ندارد.
- پلتفرم: **اندروید** (حداقل API 21 / Android 5.0).
- از **Kotlin** و **Java** قابل استفاده است.
- بدون هیچ مجوز خطرناک و بدون دیالوگ درخواست دسترسی از کاربر.
- تمام متدهای عمومی **غیرمسدودکننده (non-blocking)** هستند؛ درخواست شبکه در پس‌زمینه انجام می‌شود و نتیجه روی **ترد اصلی** برمی‌گردد.

> **نکته مهم درباره نوع خلاقیت:** شما تعیین نمی‌کنید که آگهی تصویری باشد یا ویدیویی. سرور بر اساس جایگاه تصمیم می‌گیرد و SDK به‌صورت خودکار پخش‌کننده درست را انتخاب می‌کند. کد شما در هر دو حالت یکسان است.

---

## ۲. پیش‌نیازها

<div dir="ltr">

| مورد | مقدار |
|------|-------|
| حداقل نسخه اندروید | **API 21** (Android 5.0) |
| compileSdk پروژه | **34** یا بالاتر |
| نسخه Kotlin پروژه | **1.9** یا بالاتر |
| زبان | **Kotlin** (پیشنهادی) یا Java |
| Java/JVM target | **11** |
| سیستم بیلد | **Gradle** (Kotlin DSL یا Groovy) |

</div>

مجوزهایی که پکیج به‌صورت خودکار (از طریق Manifest Merger) به برنامه شما اضافه می‌کند:

<div dir="ltr">

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="com.google.android.gms.permission.AD_ID" />
```

</div>

> نیازی نیست این مجوزها را دستی اضافه کنید؛ مانیفستِ پکیج آن‌ها را به مانیفست نهایی برنامه شما ادغام می‌کند.

> پیش از انتشار، مجوزهای مانیفست نهایی و توضیحات حریم خصوصی برنامه را بررسی کنید. در صورت نیاز به حذف `AD_ID` از `tools:node="remove"` استفاده کنید و فضای نام `xmlns:tools="http://schemas.android.com/tools"` را در ریشه مانیفست تعریف کنید. وابستگی‌های زمان اجرا را نگه دارید.

---

## گام ۱ — افزودن پکیج (فایل AAR)

‏MagnetAd در هیچ مخزن Maven عمومی (Maven Central، JitPack و …) منتشر نشده است. تنها محل رسمی انتشار، مخزن گیت‌هاب زیر است و نصب با **فایل AAR** انجام می‌شود:

<div dir="ltr">

```
https://github.com/MagnetAds/magad-android-sdk
```

</div>

> یعنی `implementation("com.hasin:magnetad:…")` کار نمی‌کند و لازم نیست برای MagnetAd مخزن Maven به `settings.gradle.kts` اضافه کنید.

### ۱-۱) دریافت فایل AAR

فایل AAR را از مخزن بالا بگیرید و در پوشه `app/libs/` پروژه کپی کنید. اگر پوشه `libs` وجود ندارد، آن را بسازید:

<div dir="ltr">

```
<your-project>/
└── app/
    └── libs/
        └── magnetad-1.11.2.aar
```

</div>

> نام فایل شماره نسخه دارد. هنگام به‌روزرسانی، فایل قدیمی را **پاک کنید** و نام فایل را در `build.gradle.kts` عوض کنید. اگر هر دو فایل در `libs` بمانند، بیلد با خطای duplicate class شکست می‌خورد.

### ۱-۲) افزودن وابستگی‌ها

چون فایل AAR از مخزن Maven نمی‌آید، وابستگی‌های جانبی آن خودکار اضافه نمی‌شوند و **باید دستی اضافه شوند**. در فایل `build.gradle.kts` **ماژول برنامه** (app):

<div dir="ltr">

```kotlin
dependencies {
    implementation(files("libs/magnetad-1.11.2.aar"))

    implementation("org.jetbrains.kotlin:kotlin-stdlib:2.0.21")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.8.1")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.8.1")
    implementation("com.google.android.gms:play-services-ads-identifier:18.1.0")
}
```

</div>

معادل Groovy (اگر از `build.gradle` استفاده می‌کنید):

<div dir="ltr">

```groovy
dependencies {
    implementation files('libs/magnetad-1.11.2.aar')

    implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.0.21'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1'
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    implementation 'org.jetbrains.kotlinx:kotlinx-serialization-json:1.8.1'
    implementation 'org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.8.1'
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0'
}
```

</div>

- بدون این وابستگی‌ها پروژه build می‌شود، ولی در زمان اجرا با خطای `NoClassDefFoundError` کرش می‌کند.
- نسخه‌های وابستگی‌های بالا با این انتشار هماهنگ هستند؛ پیش از تغییر، سازگاری را بررسی کنید.
- اگر پروژه از قبل یکی از این وابستگی‌ها را تعریف کرده است، همان تعریف را به‌روز کنید. وقتی SDKهای دیگر یا قواعد انتخاب نسخه دخالت دارند، نسخه‌های نهایی زمان اجرا را بررسی کنید.
- وابستگی `play-services-ads-identifier` در زمان اجرا الزامی است. حتی اگر مجوز `AD_ID` را از مانیفست حذف می‌کنید، این کتابخانه را نگه دارید. حذف کتابخانه می‌تواند هنگام درخواست آگهی باعث `NoClassDefFoundError` شود.

### بررسی نسخه‌های Serialization

در ترکیب آزمایش‌شده، **JSON و Core هر دو روی نسخهٔ `1.8.1` هستند**. ترکیب JSON نسخهٔ `1.8.1` با Core قدیمی‌تر می‌تواند هنگام پردازش پاسخ آگهی باعث `AbstractMethodError` شود.

از ریشهٔ پروژهٔ اندروید، نسخه‌های نهایی زمان اجرا را بررسی کنید:

<div dir="ltr">

```shell
./gradlew :app:dependencyInsight --dependency kotlinx-serialization --configuration releaseRuntimeClasspath
```

</div>

در ویندوز از `gradlew.bat` استفاده کنید. اگر نام ماژول اپ متفاوت است، `app` را تغییر دهید. برای پروژه‌های دارای flavor، نام configuration بیلد دارای خطا را وارد کنید؛ مثلاً `productionReleaseRuntimeClasspath`.

نسخه‌های انتخاب‌شدهٔ `kotlinx-serialization-json-jvm` و `kotlinx-serialization-core-jvm` را بررسی کنید. قواعد `force` و `strictly`، جایگزینی وابستگی‌ها و فایل‌های خام این کتابخانه‌ها را هم بررسی کنید. Core و JSON را با نسخه‌های آزمایش‌شدهٔ بالا هماهنگ کنید. اگر SDK دیگری نسخه‌های جدیدتر می‌خواهد، سازگاری آن ترکیب را بررسی کنید و نسخهٔ قدیمی‌تر را تحمیل نکنید.

### ۱-۳) مخزن‌های وابستگی‌ها

وابستگی‌های بالا از مخزن‌های عمومی می‌آیند، پس `settings.gradle.kts` باید این مخزن‌ها را داشته باشد (معمولاً از قبل دارد):

<div dir="ltr">

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

</div>

> اگر `dl.google.com` در دسترس نیست (مسدودسازی منطقه‌ای)، میرور `maven { url = uri("https://maven.myket.ir/") }` را **قبل از** `google()` اضافه کنید. این فقط میرور وابستگی‌های عمومی است و خود MagnetAd آنجا منتشر نشده است.

---

## گام ۲ — تنظیمات مانیفست و پروگارد

### ۲-۱) مانیفست (خودکار)

پکیج موارد زیر را به‌صورت خودکار به مانیفست نهایی برنامه ادغام می‌کند و **نیازی به تنظیم دستی ندارید**:

- مجوزهای `INTERNET` و `ACCESS_NETWORK_STATE` و `AD_ID`.
- عنصر `<queries>` برای تشخیص نصب بودن مارکت‌ها (بازار / مایکت / گوگل‌پلی) در اندروید ۱۱ به بالا.

### ۲-۲) پروگارد / R8 (خودکار)

قوانین لازم برای حفظ کلاس‌های SDK از طریق `consumer-rules.pro` به‌صورت خودکار اعمال می‌شوند و **نیازی به افزودن قانون دستی نیست**.

---

## گام ۳ — دریافت شناسه‌ها

از پنل ناشر Magnet دو شناسه دریافت می‌کنید:

- ‏**App Id**: در `AdConfig` هنگام `initialize` استفاده می‌شود.
- ‏**Placement Id**: شناسه جایگاه؛ در `getInterstitialAd` استفاده می‌شود.

> نوع جایگاه (عادی یا جایزه‌دار) هنگام ساخت آن در پنل مشخص می‌شود، نه در کد شما. برای هر نوع، یک Placement Id جداگانه بگیرید.

---

## گام ۴ — راه‌اندازی SDK

‏SDK را **یک‌بار** و در کلاس `Application` مقداردهی اولیه کنید. این فراخوانی بلافاصله برمی‌گردد؛ بارگذاری آگهی را پس از دریافت `onInitComplete(true)` شروع کنید.

<div dir="ltr">

```kotlin
import android.app.Application
import android.util.Log
import com.hasin.magnetad.AdConfig
import com.hasin.magnetad.MagnetAdManager

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        MagnetAdManager.initialize(
            application = this,
            config = AdConfig(
                appId = "YOUR-APP-ID",
                debugMode = BuildConfig.DEBUG,
                videoVolume = 1f
            ),
            onInitComplete = { success ->

                Log.d("MagnetAd", "init success = $success")
            }
        )
    }

    override fun onTrimMemory(level: Int) {
        super.onTrimMemory(level)
        MagnetAdManager.onTrimMemory(level)
    }
}
```

</div>

سپس کلاس Application خود را در مانیفست ثبت کنید:

<div dir="ltr">

```xml
<application
    android:name=".MyApplication"
    ... >
```

</div>

> ساختن نمونه `InterstitialAd` جای انتظار برای راه‌اندازی موفق را نمی‌گیرد. اگر `onInitComplete` مقدار `false` برگرداند، می‌توانید بعداً `initialize` را با همان پارامترها تکرار کنید؛ هر بار فقط یک تلاش در جریان باشد و بین تلاش‌ها فاصله بگذارید.

---

## گام ۵ — بارگذاری و نمایش آگهی

بارگذاری را پس از دریافت `onInitComplete(true)` شروع کنید. نمونه‌های زیر فرض می‌کنند راه‌اندازی موفق بوده است.

بارگذاری و نمایش کاملاً جدا و صریح‌اند: شما با `requestAd` آگهی را بارگذاری می‌کنید، در صورت موفقیت یک `adId` یک‌بارمصرف دریافت می‌کنید، و همان شناسه را هر وقت خواستید به `show` می‌دهید. SDK هرگز به‌خودی‌خود و بدون فراخوانی صریح شما آگهی بارگذاری نمی‌کند. قاعده طلایی: **آگهی را زودتر بارگذاری کنید، `adId` را نگه دارید، و در یک نقطه طبیعی بازی یا برنامه نمایش دهید.**

<div dir="ltr">

```kotlin
import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import com.hasin.magnetad.*

class MainActivity : ComponentActivity() {

    private var interstitialAd: InterstitialAd? = null
    private var cachedAdId: String? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        interstitialAd = MagnetAdManager.getInterstitialAd(placementId = "YOUR-PLACEMENT-ID")

        interstitialAd?.setAdListener(object : AdListener() {
            override fun onAdShown() {  }
            override fun onAdClicked() {  }
            override fun onAdDismissed() {  }

            override fun onAdFailedToShow(error: AdError) {
                Log.w("MagnetAd", "show failed: ${error.code}")
            }
        })

        interstitialAd?.requestAd(this) { result ->
            when (result) {
                is AdLoadResult.Success -> {

                    cachedAdId = result.adId
                    cachedAdId?.let { interstitialAd?.show(this@MainActivity, it) }
                }
                is AdLoadResult.Failure -> {
                    Log.w("MagnetAd", "load failed: ${result.error.code}")
                }
            }
        }
    }

    override fun onDestroy() {
        super.onDestroy()

        interstitialAd?.destroy()
        interstitialAd = null
    }
}
```

</div>

> **نمونه `InterstitialAd` را نگه دارید.** هر بار که `getInterstitialAd` را صدا بزنید یک نمونه **کاملاً تازه** با کش خالی ساخته می‌شود. اگر موقع نمایش دوباره `getInterstitialAd` را صدا بزنید، `show` با خطای `AD_NOT_READY` برمی‌گردد؛ چون `adId` متعلق به همان نمونه‌ای است که بارگذاری را انجام داده، نه به جایگاه.

> برای نمایش دوباره آگهی، دوباره `requestAd` را صدا بزنید و `adId` تازه‌ای بگیرید. هر `adId` فقط برای یک بار `show` معتبر است و به‌محض نمایش یا انقضا از رده خارج می‌شود.

---

## گام ۶ — رویدادها (AdListener) و نتیجهٔ بارگذاری (AdLoadResult)

نتیجه بارگذاری از طریق `AdListener` نمی‌آید؛ همان کال‌بکی که به `requestAd` می‌دهید یک `AdLoadResult` دریافت می‌کند:

<div dir="ltr">

| مقدار `AdLoadResult` | معنی |
|------------------------|------|
| `AdLoadResult.Success(adId)` | آگهی و محتوای آن آماده‌اند؛ `adId` را نگه دارید و به `show` بدهید. |
| `AdLoadResult.Failure(error)` | بارگذاری ناموفق بود (شبکه، سرور، نبود موجودی و …). |

</div>

`AdListener` فقط رویدادهای **بعد از `show`** را گزارش می‌دهد:

<div dir="ltr">

| رویداد | زمان فراخوانی |
|--------|----------------|
| `onAdShown()` | آگهی روی صفحه ظاهر شد. |
| `onAdClicked()` | کلیک معتبر پذیرفته شد. آگهی تمام‌صفحه، از جمله HTML5، پس از باز کردن مقصد کلیک بسته می‌شود و سپس `onAdDismissed()` فراخوانی می‌شود. ادامه کار برنامه را در کال‌بک بسته شدن مدیریت کنید. |
| `onAdDismissed()` | آگهی بسته شد: با دکمه ✕، بعد از کلیک کاربر، یا چون Activity در حین نمایش آگهی دوباره ساخته شد (آگهی دوباره نمایش داده نمی‌شود). |
| `onAdFailedToShow(error)` | نمایش ممکن نشد (`adId` نامعتبر یا مصرف‌شده، انقضا، در دسترس نبودن Activity، خطای پخش ویدیو و …). |
| `onRewarded()` | فقط برای آگهی جایزه‌دار: کاربر ویدیو را تا آستانه لازم دید و جایزه باید داده شود. اگر کاربر پیش از آن آگهی را ببندد، صدا زده نمی‌شود. |

</div>

> تمام کال‌بک‌ها، چه کال‌بک `requestAd` و چه رویدادهای `AdListener`، روی **ترد اصلی (Main)** فراخوانی می‌شوند، پس می‌توانید مستقیماً UI را به‌روزرسانی کنید.

---

## گام ۷ — آگهی ویدیویی و جایزه‌دار

### تفاوت کد

**هیچ.** همان `getInterstitialAd` و `requestAd` و `show` را صدا می‌زنید. تنها کاری که برای جایگاه جایزه‌دار باید بکنید، override کردن `onRewarded()` است:

<div dir="ltr">

```kotlin
private lateinit var rewardedAd: InterstitialAd
private var rewardedAdId: String? = null

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    rewardedAd = MagnetAdManager.getInterstitialAd("YOUR-REWARDED-PLACEMENT-ID")

    rewardedAd.setAdListener(object : AdListener() {
        override fun onRewarded() {

            showCoinAnimation()
        }

        override fun onAdDismissed() {
            rewardedAdId = null
            preloadRewarded()
        }

        override fun onAdFailedToShow(error: AdError) {
            rewardedAdId = null
        }
    })

    preloadRewarded()
}

private fun preloadRewarded() {
    rewardedAd.requestAd(this) { result ->
        rewardedAdId = (result as? AdLoadResult.Success)?.adId
    }
}

private fun onWatchForCoinsClicked() {
    rewardedAdId?.let { rewardedAd.show(this, it) }
}
```

</div>

### تشخیص نوع جایگاه در کد

پس از بارگذاری موفق، `placementType` جایگاه جایزه‌دار را از آگهی تمام‌صفحه عادی متمایز می‌کند؛ این مقدار نوع تصویر، ویدیو یا HTML5 را مشخص نمی‌کند:

<div dir="ltr">

```kotlin
when (rewardedAd.placementType) {
    PlacementType.REWARDED     -> {  }
    PlacementType.INTERSTITIAL -> {  }
    null                       -> {  }
}
```

</div>

## کنترل صدای ویدیو

این تنظیمات روی صدای تبلیغات ویدیویی و HTML5، از جمله هنگام نمایش، اعمال می‌شوند.

صدای اولیه را در `AdConfig` تعیین می‌کنید و هر زمان، حتی وسط پخش، می‌توانید تغییرش دهید:

<div dir="ltr">

```kotlin
MagnetAdManager.setVideoVolume(0.5f)
MagnetAdManager.getVideoVolume()

MagnetAdManager.setVideoMuted(true)
MagnetAdManager.isVideoMuted()
```

</div>

> ‏`setVideoMuted(false)` صدا را به همان مقداری برمی‌گرداند که پیش از بی‌صدا کردن تنظیم شده بود. این متدها را از هر تردی می‌توانید صدا بزنید.

> اگر بازی شما دکمه صدا دارد، وضعیت آن را هنگام `initialize` در `AdConfig.videoVolume` بدهید و بعد از آن با همین متدها هماهنگ نگه دارید. تغییر دادن مستقیم فیلد `AdConfig` بعد از `initialize` اثری ندارد.

---

## استفاده همزمان از چند جایگاه

اگر هم جایگاه عادی دارید و هم جایزه‌دار، برای هرکدام یک نمونه جدا بسازید و هر دو را به‌عنوان فیلد نگه دارید. نمونه‌ها کاملاً مستقل‌اند: هرکدام کش، کال‌بک و چرخه عمر خودش را دارد و درخواست همزمان هیچ تداخلی ایجاد نمی‌کند.

<div dir="ltr">

```kotlin
private lateinit var interstitialAd: InterstitialAd
private lateinit var rewardedAd: InterstitialAd

interstitialAd = MagnetAdManager.getInterstitialAd("PLACEMENT-INTERSTITIAL")
rewardedAd     = MagnetAdManager.getInterstitialAd("PLACEMENT-REWARDED")
```

</div>

> در هر لحظه فقط **یک** آگهی را نمایش دهید. SDK جلوی نمایش همزمان دو آگهی را نمی‌گیرد و نتیجه‌اش دو دیالوگ روی هم خواهد بود.

> در `onDestroy` روی هر دو نمونه `destroy()` را صدا بزنید.

---

## بنر تطبیقی

برای بنر یک Placement Id جدا از پنل بگیرید. پس از موفقیت راه‌اندازی، `BannerAdView` را با context صفحه و روی ترد اصلی بسازید. عرض را تمام فضای موجود و ارتفاع را `WRAP_CONTENT` قرار دهید.

<div dir="ltr">

```kotlin
import com.hasin.magnetad.AdError
import com.hasin.magnetad.BannerAdListener
import com.hasin.magnetad.BannerAdView

private var banner: BannerAdView? = null

private fun attachBanner(container: android.widget.FrameLayout) {
    val view = BannerAdView(this)
    view.setBannerAdListener(object : BannerAdListener() {
        override fun onAdFailedToLoad(error: AdError) {
            android.util.Log.w("MagnetAd", error.code)
        }
    })
    container.addView(view, android.widget.FrameLayout.LayoutParams(
        android.view.ViewGroup.LayoutParams.MATCH_PARENT,
        android.view.ViewGroup.LayoutParams.WRAP_CONTENT
    ))
    banner = view
    view.loadAd("YOUR-BANNER-PLACEMENT-ID")
}
```

</div>

در `onDestroy` اکتیویتی یا `onDestroyView` فرگمنت، `banner?.destroy()` را فراخوانی و مرجع آن را پاک کنید. نمونه نابودشده قابل استفاده مجدد نیست.

بنر به‌روزرسانی را مدیریت می‌کند. تایمر جدا نسازید و از کال‌بک خطا، اندازه‌گیری یا بازترکیب Compose بارگذاری نکنید. برای کنترل موقت از `pauseAutoRefresh()` و `resumeAutoRefresh()` استفاده کنید. بنر را روی کنترل‌های برنامه یا نوارهای سیستم قرار ندهید.

پیش از اولین نمایش موفق، بنر در وضعیت `GONE` می‌ماند و فضایی در چیدمان نمی‌گیرد. ناموفق بودن به‌روزرسانی، آگهی فعلی را حذف نمی‌کند. مخفی کردن بنر یا والد آن، بارگذاری و به‌روزرسانی را متوقف می‌کند؛ با نمایش دوباره، کار معلق می‌تواند ادامه پیدا کند. فقط اگر طراحی برنامه نیاز دارد، دور بنر فضای خالی ثابت در نظر بگیرید.

رویدادهای `BannerAdListener` شامل `onAdLoaded()`، `onAdFailedToLoad(error)`، `onAdImpression()`، `onAdClicked()` و `onAdHeightChanged(heightPx)` هستند. رویداد بارگذاری و خطا ممکن است در طول عمر بنر چند بار رخ دهد. کلیک روی بنر آن را نمی‌بندد.

مقدار `getAdHeightPx()` پیش از اندازه‌گیری برابر `-1` است. برای عرض مشخص می‌توانید از `BannerAdView.computeHeightPx(context, widthPx)` استفاده کنید. همه این اندازه‌ها بر حسب پیکسل هستند. در Compose ساخت و بارگذاری را یک بار در `AndroidView.factory` انجام دهید و هنگام خروج از composition، نمونه را نابود کنید؛ در `update` بارگذاری نکنید.

در Java از `new BannerAdView(activity)` و `new BannerAdListener()` استفاده کنید.

برای خطاهای `UNKNOWN_PLACEMENT` و `PLACEMENT_INACTIVE` تنظیمات جایگاه را بررسی کنید. در صورت `THROTTLED`، `NO_ELIGIBLE_CAMPAIGN`، `FREQUENCY_CAPPED` یا `REJECTED_DEVICE` درخواست فوری تکرار نکنید و مدیریت به‌روزرسانی را به بنر بسپارید.

## مرجع کامل API

<div dir="ltr">

```kotlin
object MagnetAdManager {
    fun initialize(
        application: Application,
        config: AdConfig,
        onInitComplete: ((success: Boolean) -> Unit)? = null
    )
    fun getInterstitialAd(placementId: String): InterstitialAd
    fun isInitialized(): Boolean
    fun getSDKVersion(): String
    fun getConfig(): AdConfig?

    fun setVideoVolume(volume: Float)
    fun getVideoVolume(): Float
    fun setVideoMuted(muted: Boolean)
    fun isVideoMuted(): Boolean

    fun clearCache()
    fun shutdown()
    fun onTrimMemory(level: Int)
}

class InterstitialAd {
    val state: AdState
    val placementType: PlacementType?

    fun setAdListener(listener: AdListener)
    fun isAdReady(): Boolean
    fun requestAd(
        context: Context,
        timeoutMs: Long = DEFAULT_REQUEST_TIMEOUT_MS,
        callback: AdLoadCallback
    )
    fun show(activity: Activity, adId: String)
    fun destroy()
}

fun interface AdLoadCallback {
    fun onResult(result: AdLoadResult)
}

class BannerAdView(context: Context, attrs: AttributeSet? = null, defStyleAttr: Int = 0) : FrameLayout {
    fun loadAd(placementId: String)
    fun setBannerAdListener(listener: BannerAdListener)
    fun pauseAutoRefresh()
    fun resumeAutoRefresh()
    fun getAdHeightPx(): Int
    fun destroy()

    companion object {
        @JvmStatic fun computeHeightPx(context: Context, widthPx: Int): Int
    }
}

abstract class BannerAdListener {
    open fun onAdLoaded()
    open fun onAdFailedToLoad(error: AdError)
    open fun onAdImpression()
    open fun onAdClicked()
    open fun onAdHeightChanged(heightPx: Int)
}

abstract class AdListener {
    open fun onAdShown()
    open fun onAdDismissed()
    open fun onAdClicked()
    open fun onAdFailedToShow(error: AdError)
    open fun onRewarded()
}

sealed class AdLoadResult {
    data class Success(val adId: String) : AdLoadResult()
    data class Failure(val error: AdError) : AdLoadResult()
}

enum class PlacementType { INTERSTITIAL, REWARDED, BANNER }

enum class AdState { IDLE, LOADING, LOADED, SHOWING, DESTROYED }

data class AdConfig(
    val appId: String,
    var debugMode: Boolean = false,
    val cacheSizeMb: Int = 50,
    var videoVolume: Float = 1f
)

data class AdError(val code: String, val message: String)
```

</div>

<div dir="ltr">

| متد | توضیح |
|-----|-------|
| `initialize(app, config, onInitComplete?)` | یک‌بار در `Application` صدا بزنید. غیرمسدودکننده. |
| `getInterstitialAd(placementId)` | یک نمونه **جدید** برای جایگاه موردنظر می‌سازد. پیش از `initialize` یا با شناسه خالی، exception می‌دهد. نمونه را نگه دارید و برای هر نمایش دوباره نسازید. |
| `state` | وضعیت لحظه‌ای نمونه؛ برای تشخیص «آگهی‌ای که فکر می‌کردم در حال نمایش است دیگر نیست» بدون انتظار برای کال‌بک. |
| `placementType` | جایگاه آگهی تمام‌صفحه بارگذاری‌شده، یعنی `INTERSTITIAL` یا `REWARDED`؛ پیش از بارگذاری موفق `null` است. این مقدار نوع تصویر، ویدیو یا HTML5 را مشخص نمی‌کند. |
| `isAdReady()` | آیا یک آگهیِ معتبر و منقضی‌نشده هم‌اکنون در کش آماده نمایش است. |
| `requestAd(context, timeoutMs?, callback)` | بارگذاری صریح آگهی در پس‌زمینه، با سقف زمانی کل (پیش‌فرض ۳۰ ثانیه؛ پس از آن `callback` با `AdErrorCode.TIMEOUT` صدا زده می‌شود). نتیجه فقط از طریق همین `callback` می‌آید. از هر تردی قابل فراخوانی است. SDK هیچ‌گاه خودکار بارگذاری نمی‌کند. اگر آگهی معتبری از قبل آماده باشد، همان `adId` بدون بارگذاری جدید بازگردانده می‌شود. اگر بارگذاری در جریان باشد، هر فراخوان نتیجه همان بارگذاری را دریافت می‌کند. |
| `show(activity, adId)` | نمایش آگهیِ متناظر با `adId`. باید یک **Activity** فعال باشد. `adId` باید از آخرین `AdLoadResult.Success` باشد و هنوز مصرف نشده باشد. |
| `destroy()` | در `onDestroy` صدا بزنید تا منابع آزاد شوند. |
| `setVideoVolume(v)` / `setVideoMuted(b)` | کنترل صدای آگهی ویدیویی و HTML5، حتی هنگام نمایش. |
| `shutdown()` | خاموش کردن کامل SDK (به‌ندرت لازم است). |

</div>

---

## کدهای خطا

این مقادیر در `AdError.code` قرار می‌گیرند:

<div dir="ltr">

| کد | معنی |
|----|------|
| `SDK_NOT_INITIALIZED` | پیش از `initialize` فراخوانی شده است. |
| `NETWORK_ERROR` | سرور در دسترس نبود یا خطای اتصال رخ داد. |
| `SERVER_ERROR` | خطای سمت سرور (وضعیت HTTP غیرموفق). |
| `INVALID_RESPONSE` | پاسخ سرور قابل پارس نبود. |
| `NO_FILL` | در این لحظه آگهی مناسبی برای این جایگاه موجود نبود. حالت عادی است، نه خطا. درخواست را پشت‌سرهم تکرار نکنید. |
| `ASSET_LOAD_FAILED` | آماده‌سازی محتوای آگهی ناموفق بود. خطای بارگذاری را مدیریت کنید و بعداً دوباره تلاش کنید. |
| `UNEXPECTED_AD_TYPE` | سرور نوع خلاقیتی برگرداند که این نسخه SDK پشتیبانی نمی‌کند. |
| `TIMEOUT` | بارگذاری از سقف زمانی `timeoutMs` گذشت. |
| `AD_NOT_READY` | `show` با `adId`ای صدا زده شد که با آگهی بارگذاری‌شده مطابقت ندارد؛ مثلاً هنوز `requestAd` صدا نزده‌اید، همان `adId` قبلاً نمایش داده شده، یا نمونه `InterstitialAd` را دوباره ساخته‌اید. |
| `AD_EXPIRED` | مدت اعتبار آگهیِ بارگذاری‌شده تمام شده است؛ دوباره `requestAd` بزنید. |
| `ACTIVITY_UNAVAILABLE` | Activity در حال بسته شدن یا نابودی بود. |
| `SHOW_FAILED` | نمایش آگهی با خطا مواجه شد. |
| `VIDEO_PLAYBACK_ERROR` | پخش‌کننده ویدیو خطا داد. |
| `VIDEO_SERVER_DIED` | سرویس پخش‌کننده سیستم از کار افتاد. |
| `VIDEO_TIMEOUT` | پخش ویدیو گیر کرد و محافظ توقف آن را بست. |
| `UNKNOWN` | خطای نامشخص. |

</div>

> به‌جای تحلیل متن پیام، روی `error.code` شرط بگذارید (این مقادیر پایدارند).

---

## عیب‌یابی مشکلات رایج

<div dir="ltr">

| نشانه | علت و راه‌حل |
|-------|--------------|
| `SDK_NOT_INITIALIZED` یا استثنا هنگام `getInterstitialAd` | `MagnetAdManager.initialize(...)` را در `Application.onCreate` صدا نزده‌اید یا کلاس Application در مانیفست ثبت نشده است. |
| بارگذاری همیشه با `NETWORK_ERROR` شکست می‌خورد | دسترسی اینترنت و در دسترس بودن سرور را بررسی کنید. |
| همیشه `NO_FILL` می‌گیرید | موجودی آگهی ممکن است موقتاً در دسترس نباشد. شناسه‌ها و فعال بودن جایگاه را بررسی کنید و بعداً تلاش کنید؛ درخواست را در حلقه تکرار نکنید. |
| `AD_NOT_READY` هنگام `show` | یا `adId` نامعتبر است، یا پیش از دریافت `AdLoadResult.Success` صدا زده‌اید، یا همان `adId` قبلاً مصرف شده، یا **نمونه `InterstitialAd` را دوباره ساخته‌اید**. نمونه را به‌عنوان فیلد نگه دارید. |
| `AD_EXPIRED` هنگام `show` | فاصله بین بارگذاری و نمایش از مدت اعتبار آگهی بیشتر شده است؛ در کال‌بک خطا دوباره `requestAd` بزنید. |
| `onRewarded` هرگز صدا زده نمی‌شود | یا جایگاه جایزه‌دار نیست (Placement Id را بررسی کنید)، یا کاربر ویدیو را تا آستانه ندیده است. با `debugMode = true` لاگ‌ها را ببینید. |
| ویدیو دیر شروع می‌شود | ویدیو پیش از نمایش کامل دانلود می‌شود، پس تأخیر در `requestAd` است نه در `show`. آگهی را زودتر بارگذاری کنید. |
| `VIDEO_TIMEOUT` می‌گیرید | پخش‌کننده گیر کرده است. اگر تکرار می‌شود، مدل دستگاه و فرمت ویدیو را به تیم Magnet گزارش دهید. |
| خطای duplicate class بعد از به‌روزرسانی | فایل AAR قدیمی هنوز در `app/libs` است. آن را پاک کنید و نام فایل را در `build.gradle.kts` به‌روز کنید. |
| ‏`NoClassDefFoundError` هنگام اجرا | وابستگی‌های جانبی SDK اضافه نشده‌اند. فهرست بخش ۱-۲ را به `build.gradle.kts` اضافه کنید. |
| ‏`AbstractMethodError` هنگام پردازش پاسخ آگهی | نسخه‌های نهایی Serialization Core و JSON و قواعد تحمیل نسخهٔ قدیمی را بررسی کنید؛ بخش «بررسی نسخه‌های Serialization» را ببینید. |
| ‏Gradle نمی‌تواند وابستگی‌ها را دانلود کند | `dl.google.com` در دسترس نیست؛ میرور `maven { url = uri("https://maven.myket.ir/") }` را قبل از `google()` قرار دهید. |
| خطای `module was compiled with an incompatible version of Kotlin` | نسخه Kotlin پروژه شما قدیمی‌تر از 1.9 است؛ آن را به‌روزرسانی کنید. |
| مارکت نصب‌شده باز نمی‌شود و به مرورگر می‌رود | بخش `<queries>` هنگام merge حذف شده است؛ خروجی merged manifest بیلد را بررسی کنید (باید سه پکیج مارکت را داشته باشد). |

</div>

برای دیباگ بهتر، در `AdConfig` مقدار `debugMode = true` قرار دهید تا لاگ‌های SDK با تگ `MagnetAd` در **logcat** چاپ شوند.

---

## محدودیت‌ها

- آگهی تمام‌صفحه تصویری، ویدیویی و HTML5، ویدیوی جایزه‌دار و بنر تطبیقی پشتیبانی می‌شوند. HTML5 جایزه ندارد. API عمومی برای آگهی Native ارائه نشده است.
- در هر لحظه فقط یک آگهی تمام‌صفحه نمایش دهید.
- فقط **اندروید** (API 21 به بالا).

---

*نسخه SDK: `1.11.2` (مطابق مقدار `MagnetAdManager.getSDKVersion()`).*

</div>
