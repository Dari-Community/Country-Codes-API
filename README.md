# Country Codes API

یک API عمومی و رایگان از طرف [Dari Community](https://github.com/Dari-Community) برای دریافت نام کشورها و قلمروها به زبان‌های دری، انگلیسی و پشتو، همراه با کدهای استاندارد ISO و کدهای تماس بین‌المللی.

**نسخه فعلی:** `0.1.0`

## استفاده از API

برای استفاده از اطلاعات، فایل JSON را مستقیماً از آدرس عمومی زیر در پروژه خود فراخوانی کنید. نیازی به دانلود، نصب پکیج، کلید API یا ساخت سرور نیست.

### فهرست کامل کشورها

```text
https://dari-community.github.io/country-codes-api/api/v1/countries.json
```

### نسخه فشرده

```text
https://dari-community.github.io/country-codes-api/api/v1/countries.min.json
```

## نمونه استفاده با JavaScript

```js
const API_URL =
  "https://dari-community.github.io/country-codes-api/api/v1/countries.json";

const response = await fetch(API_URL);

if (!response.ok) {
  throw new Error(`Country Codes API: ${response.status}`);
}

const { countries } = await response.json();

console.log(countries);
```

### دریافت اطلاعات یک کشور

برای نمونه، افغانستان را با کد ISO دوحرفی پیدا می‌کنیم:

```js
const afghanistan = countries.find(
  (country) => country.iso2 === "AF"
);

console.log(afghanistan.name.fa); // افغانستان
console.log(afghanistan.name.en); // Afghanistan
console.log(afghanistan.name.ps); // افغانستان
console.log(afghanistan.callingCode); // +93
```

## ساختار اطلاعات

هر کشور یا قلمرو با ساختار زیر ارائه می‌شود:

```json
{
  "id": "af",
  "name": {
    "en": "Afghanistan",
    "fa": "افغانستان",
    "ps": "افغانستان"
  },
  "iso2": "AF",
  "iso3": "AFG",
  "numeric": "004",
  "callingCode": "+93",
  "region": "Asia",
  "subregion": "Southern Asia",
  "flag": "🇦🇫"
}
```

## توضیح فیلدها

| فیلد | توضیح |
| --- | --- |
| `id` | شناسه کوچک‌شده بر اساس کد ISO دوحرفی |
| `name.fa` | نام کشور به دری |
| `name.en` | نام کشور به انگلیسی |
| `name.ps` | نام کشور به پشتو |
| `iso2` | کد ISO دوحرفی |
| `iso3` | کد ISO سه‌حرفی |
| `numeric` | کد عددی ISO؛ به شکل رشته برای حفظ صفرهای آغازین |
| `callingCode` | کد تماس بین‌المللی؛ مانند `+93` |
| `region` | منطقه جغرافیایی |
| `subregion` | زیرمنطقه جغرافیایی |
| `flag` | پرچم کشور به شکل Emoji |

## منابع و مراجع رسمی

این پروژه از استانداردهای بین‌المللی و داده‌های محلی‌سازی‌شده استفاده می‌کند. لینک مراجع اصلی:

1. **استاندارد ISO 3166-1 — کد کشورهای جهان:** [وب‌سایت رسمی ISO](https://www.iso.org/standard/72482.html). این استاندارد کدهای دوحرفی، سه‌حرفی و عددی کشورها را تعریف می‌کند.
2. **توصیه‌نامه ITU-T E.164 — طرح شماره‌گذاری مخابراتی بین‌المللی:** [صفحه رسمی ITU](https://www.itu.int/rec/T-REC-E.164/en). مرجع استاندارد کدهای تماس بین‌المللی است.
3. **توصیه‌نامه ITU-T E.164.1 — روش تخصیص کدهای E.164:** [صفحه رسمی ITU](https://www.itu.int/rec/T-REC-E.164.1/en). درباره معیارها و روند تخصیص و پس‌گرفتن کدها معلومات می‌دهد.
4. **Unicode CLDR — نام‌های محلی‌سازی‌شده کشورها و قلمروها:** [وب‌سایت CLDR](https://cldr.unicode.org/) و [مخزن رسمی داده‌های CLDR در GitHub](https://github.com/unicode-org/cldr-json). مبنای نام‌های کشورها در زبان‌های مختلف است.
5. **ISO Online Browsing Platform:** [جستجوی رسمی استاندارد ISO 3166](https://www.iso.org/obp/ui/#search). برای بررسی کدها و اطلاعات به‌روز استاندارد ISO.

### یادداشت درباره داده‌ها

- شناسه‌های کشورها بر اساس استاندارد ISO 3166-1 هستند.
- نام‌های دری، انگلیسی و پشتو بر اساس داده‌های Unicode CLDR تهیه شده‌اند. پیشنهاد می‌شود نام‌ها از نگاه کاربرد رایج در افغانستان نیز بازبینی شوند.
- کد تماس ممکن است میان چند کشور یا قلمرو مشترک باشد؛ بنابراین کد تماس شناسه یکتای کشور نیست.
- مقدار `null` یعنی در این دیتاست کد تماس مستقل برای آن قلمرو ارائه نشده است.
- این پروژه ابزار تجزیه یا اعتبارسنجی شماره تلفن نیست. برای کاربردهای حساس مخابراتی، اطلاعات را مستقیماً با اسناد ITU و طرح شماره‌گذاری رسمی هر کشور بررسی کنید.
- اطلاعات این API ایستا است و از ISO یا ITU به‌صورت زنده دریافت نمی‌شود؛ تغییرات از طریق به‌روزرسانی مخزن منتشر خواهند شد.

## نسخه‌بندی

مسیر API به‌شکل نسخه‌دار نگهداری می‌شود (`/api/v1/`) تا پروژه‌هایی که از نسخه فعلی استفاده می‌کنند با تغییرات بعدی خراب نشوند.

به‌روزرسانی‌های سازگار با ساختار فعلی در نسخه `v1` منتشر می‌شوند. تغییرات ناسازگار در ساختار پاسخ باید در نسخه جدید، مانند `/api/v2/`، ارائه شوند.

## درباره پروژه

ساخته‌شده برای جامعه دری‌زبان توسط [Dari Community](https://dari-community.github.io/).

