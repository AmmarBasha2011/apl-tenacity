# مكتبة tenacity للغة APL

كلمات عربية للغة APL تلف tenacity, tenacity.after, tenacity.asyncio, tenacity.asyncio.retry, tenacity.before, tenacity.before_sleep, tenacity.nap, tenacity.retry, tenacity.stop, tenacity.tornadoweb, tenacity.wait.

## التثبيت

```
عمار مكتبة تحميل tenacity
```

أو من داخل مشروعك:

```apl
استورد tenacity
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها tenacity، tenacity.after، tenacity.asyncio، tenacity.asyncio.retry، tenacity.before، tenacity.before_sleep، tenacity.nap، tenacity.retry، tenacity.stop، tenacity.tornadoweb، tenacity.wait، فلازم تكون متسطبة:

```
pip install tenacity tenacity.after tenacity.asyncio tenacity.asyncio.retry tenacity.before tenacity.before_sleep tenacity.nap tenacity.retry tenacity.stop tenacity.tornadoweb tenacity.wait
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تيناسيتي_أساس_اكتيون` | `tenacity.BaseAction` | دالة |
| `تيناسيتي_أساس_ريترينج` | `tenacity.BaseRetrying` | دالة |
| `تيناسيتي_أساس_ريترينج_انسخ` | `tenacity.BaseRetrying.copy` | دالة |
| `تيناسيتي_أساس_ريترينج_بداية` | `tenacity.BaseRetrying.begin` | دالة |
| `تيناسيتي_أساس_ريترينج_تكرار` | `tenacity.BaseRetrying.iter` | دالة |
| `تيناسيتي_أساس_ريترينج_يغلف` | `tenacity.BaseRetrying.wraps` | دالة |
| `تيناسيتي_إعادة_محاولة` | `tenacity.retry` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_أساس` | `tenacity.retry.retry_base` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_أي` | `tenacity.retry.retry_any` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_كل` | `tenacity.retry.retry_all` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_ونليس_استثناء_نوع` | `tenacity.retry.retry_unless_exception_type` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_يف_استثناء` | `tenacity.retry.retry_if_exception` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_يف_استثناء_كاوس_نوع` | `tenacity.retry.retry_if_exception_cause_type` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_يف_استثناء_ميساج` | `tenacity.retry.retry_if_exception_message` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_يف_استثناء_نوع` | `tenacity.retry.retry_if_exception_type` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_يف_نتيجة` | `tenacity.retry.retry_if_result` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_يف_نوت_استثناء_ميساج` | `tenacity.retry.retry_if_not_exception_message` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_يف_نوت_استثناء_نوع` | `tenacity.retry.retry_if_not_exception_type` | دالة |
| `تيناسيتي_إعادة_محاولة_إعادة_محاولة_يف_نوت_نتيجة` | `tenacity.retry.retry_if_not_result` | دالة |
| `تيناسيتي_إعادة_محاولة_استدعاء_حالة` | `tenacity.RetryCallState` | دالة |
| `تيناسيتي_إعادة_محاولة_استدعاء_حالة_بريبار_فور_التالي_محاولة` | `tenacity.RetryCallState.prepare_for_next_attempt` | دالة |
| `تيناسيتي_إعادة_محاولة_استدعاء_حالة_جلب_فن_اسم` | `tenacity.RetryCallState.get_fn_name` | دالة |
| `تيناسيتي_إعادة_محاولة_استدعاء_حالة_ضبط_استثناء` | `tenacity.RetryCallState.set_exception` | دالة |
| `تيناسيتي_إعادة_محاولة_استدعاء_حالة_ضبط_نتيجة` | `tenacity.RetryCallState.set_result` | دالة |
| `تيناسيتي_إعادة_محاولة_اكتيون` | `tenacity.RetryAction` | دالة |
| `تيناسيتي_إعادة_محاولة_خطأ` | `tenacity.RetryError` | دالة |
| `تيناسيتي_إعادة_محاولة_خطأ_ريريس` | `tenacity.RetryError.reraise` | دالة |
| `تيناسيتي_إيقاف_إيقاف_أساس` | `tenacity.stop.stop_base` | دالة |
| `تيناسيتي_إيقاف_إيقاف_أي` | `tenacity.stop.stop_any` | دالة |
| `تيناسيتي_إيقاف_إيقاف_بعد_تأخير` | `tenacity.stop.stop_after_delay` | دالة |
| `تيناسيتي_إيقاف_إيقاف_بعد_محاولة` | `tenacity.stop.stop_after_attempt` | دالة |
| `تيناسيتي_إيقاف_إيقاف_قبل_تأخير` | `tenacity.stop.stop_before_delay` | دالة |
| `تيناسيتي_إيقاف_إيقاف_كل` | `tenacity.stop.stop_all` | دالة |
| `تيناسيتي_إيقاف_إيقاف_وهين_يفينت_ضبط` | `tenacity.stop.stop_when_event_set` | دالة |
| `تيناسيتي_اسينسيو_إعادة_محاولة_إعادة_محاولة_أي` | `tenacity.asyncio.retry.retry_any` | دالة |
| `تيناسيتي_اسينسيو_إعادة_محاولة_إعادة_محاولة_كل` | `tenacity.asyncio.retry.retry_all` | دالة |
| `تيناسيتي_اسينسيو_إعادة_محاولة_إعادة_محاولة_يف_استثناء` | `tenacity.asyncio.retry.retry_if_exception` | دالة |
| `تيناسيتي_اسينسيو_إعادة_محاولة_إعادة_محاولة_يف_نتيجة` | `tenacity.asyncio.retry.retry_if_result` | دالة |
| `تيناسيتي_اسينسيو_إعادة_محاولة_اسينك_إعادة_محاولة_أساس` | `tenacity.asyncio.retry.async_retry_base` | دالة |
| `تيناسيتي_اسينسيو_اسينك_ريترينج` | `tenacity.asyncio.AsyncRetrying` | دالة |
| `تيناسيتي_اسينسيو_اسينك_ريترينج_تكرار` | `tenacity.asyncio.AsyncRetrying.iter` | دالة |
| `تيناسيتي_اسينسيو_اسينك_ريترينج_يغلف` | `tenacity.asyncio.AsyncRetrying.wraps` | دالة |
| `تيناسيتي_انتظار_انتظار_أساس` | `tenacity.wait.wait_base` | دالة |
| `تيناسيتي_انتظار_انتظار_أسّي` | `tenacity.wait.wait_exponential` | دالة |
| `تيناسيتي_انتظار_انتظار_أسّي_تذبذب` | `tenacity.wait.wait_exponential_jitter` | دالة |
| `تيناسيتي_انتظار_انتظار_استثناء` | `tenacity.wait.wait_exception` | دالة |
| `تيناسيتي_انتظار_انتظار_ثابت` | `tenacity.wait.wait_fixed` | دالة |
| `تيناسيتي_انتظار_انتظار_سلسلة` | `tenacity.wait.wait_chain` | دالة |
| `تيناسيتي_انتظار_انتظار_عشوائي` | `tenacity.wait.wait_random` | دالة |
| `تيناسيتي_انتظار_انتظار_عشوائي_أسّي` | `tenacity.wait.wait_random_exponential` | دالة |
| `تيناسيتي_انتظار_انتظار_كومبين` | `tenacity.wait.wait_combine` | دالة |
| `تيناسيتي_انتظار_انتظار_لاشيء` | `tenacity.wait.wait_none` | دالة |
| `تيناسيتي_انتظار_انتظار_ينكريمينتينج` | `tenacity.wait.wait_incrementing` | دالة |
| `تيناسيتي_بعد_بعد_سجل` | `tenacity.after.after_log` | دالة |
| `تيناسيتي_بعد_بعد_نوثينج` | `tenacity.after.after_nothing` | دالة |
| `تيناسيتي_تري_اجين` | `tenacity.TryAgain` | دالة |
| `تيناسيتي_تكرار_حالة` | `tenacity.IterState` | دالة |
| `تيناسيتي_تكرار_حالة_ريسيت` | `tenacity.IterState.reset` | دالة |
| `تيناسيتي_تورنادويب_تورنادو_ريترينج` | `tenacity.tornadoweb.TornadoRetrying` | دالة |
| `تيناسيتي_دو_محاولة` | `tenacity.DoAttempt` | دالة |
| `تيناسيتي_دو_نوم` | `tenacity.DoSleep` | دالة |
| `تيناسيتي_ريترينج` | `tenacity.Retrying` | دالة |
| `تيناسيتي_فوتور` | `tenacity.Future` | دالة |
| `تيناسيتي_فوتور_كونستروكت` | `tenacity.Future.construct` | دالة |
| `تيناسيتي_قبل_قبل_سجل` | `tenacity.before.before_log` | دالة |
| `تيناسيتي_قبل_قبل_نوثينج` | `tenacity.before.before_nothing` | دالة |
| `تيناسيتي_قبل_نوم_قبل_نوم_سجل` | `tenacity.before_sleep.before_sleep_log` | دالة |
| `تيناسيتي_قبل_نوم_قبل_نوم_نوثينج` | `tenacity.before_sleep.before_sleep_nothing` | دالة |
| `تيناسيتي_محاولة_ماناجير` | `tenacity.AttemptManager` | دالة |
| `تيناسيتي_ناب_نوم` | `tenacity.nap.sleep` | دالة |
| `تيناسيتي_ناب_نوم_وسينج_يفينت` | `tenacity.nap.sleep_using_event` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `tenacity_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي tenacity، tenacity.after، tenacity.asyncio، tenacity.asyncio.retry، tenacity.before، tenacity.before_sleep، tenacity.nap، tenacity.retry، tenacity.stop، tenacity.tornadoweb، tenacity.wait، والحقوق هناك لأصحابها وبرخصتهم الأصلية. الملف ده مجرد واجهة عربية حواليها.
