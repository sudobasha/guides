# سيرفر البيت من أي مكان مع Tailscale | Your home server from anywhere with Tailscale

[العربية](#العربية) · [English](#english) · [كل الشروحات | All guides](../README.md)

## العربية

<div dir="rtl">

الوقت: نحو 20 دقيقة.

> **الفكرة:** شبكة خاصة بين أجهزتك (الموبايل واللابتوب والسيرفر) كأنها في البيت نفسه، **دون فتح أي منفذ في الراوتر**. الاتصال مشفّر بـ WireGuard. راجعنا الخطوات والأسعار على صفحات Tailscale الرسمية في 22 ديسمبر 2026. نستخدمه مع [سيرفر أوراكل](../oracle/README.md) وبرامجه [الثلاثة](../oracle-apps/README.md).

### ما تحتاج إليه قبل أن تبدأ

- حساب Google أو Microsoft أو GitHub أو Apple: Tailscale لا يصنع لك كلمة مرور، بل تدخل بأحدها.
- **فعّل التحقق بخطوتين على هذا الحساب أولًا.** من يدخل إليه يدخل شبكتك.
- سيرفر (Linux) أو أي جهاز تريد الوصول إليه، وموبايلك.

### الخطوات

**1. أنشئ الشبكة.** سجّل من [login.tailscale.com](https://login.tailscale.com/start) بالحساب الذي اخترته.

**2. ثبّته على السيرفر** ([الشرح الرسمي](https://tailscale.com/kb/1031/install-linux)):

<div dir="ltr">

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

</div>

يظهر رابط؛ افتحه وسجّل بالحساب نفسه.

**3. ثبّت التطبيق على الموبايل واللابتوب** من [صفحة التحميل](https://tailscale.com/download) (iOS وAndroid وWindows وmacOS وLinux)، وسجّل بالحساب نفسه.

**4. افتح لوحة التحكم** ([Machines](https://login.tailscale.com/admin/machines)): سترى أجهزتك، ولكل جهاز عنوان يبدأ بـ `100.`.

**5. جرّب من خارج البيت.** أطفئ الواي فاي في الموبايل، شغّل Tailscale، وافتح برنامجًا على السيرفر بعنوانه، مثل `http://100.x.y.z:2283` لـ Immich.

**6. أسماء بدل الأرقام.** فعّل **MagicDNS** من [صفحة DNS](https://login.tailscale.com/admin/dns)، فتكتب `http://homeserver:2283` بدل العنوان الرقمي.

**7. السيرفر لا يخرج من الشبكة.** الأجهزة تحتاج إلى تسجيل دخول جديد كل فترة ([Key expiry](https://tailscale.com/kb/1028/key-expiry)). للسيرفر فقط: من Machines اختر السيرفر، ثم القائمة (...)، ثم **Disable key expiry**. اترك الموبايل واللابتوب كما هما.

### التكلفة الحقيقية

- الخطة الشخصية (Personal): مجانية، حتى 6 مستخدمين وعدد غير محدود من الأجهزة، كما تقول [صفحة الأسعار](https://tailscale.com/pricing) اليوم.
- لا تفتح منافذ، ولا تحتاج إلى عنوان IP ثابت ولا اسم نطاق.

### انتبه

- **الحساب عند شركة.** الشبكة نفسها تمر مباشرة بين أجهزتك ومشفّرة، لكن من يملك حسابك يستطيع إضافة جهاز إليها. التحقق بخطوتين على حساب الدخول ليس اختياريًا.
- **تأخذ البيانات طريقًا أبطأ أحيانًا.** إذا لم يستطع جهازان الاتصال المباشر، يمر الاتصال عبر خوادم وسيطة (DERP)، مشفّرًا لكن أبطأ. `tailscale status` يبيّن ذلك.

### كيف تتراجع؟

1. على كل جهاز: `sudo tailscale logout` (أو Log out من التطبيق).
2. من Machines احذف الأجهزة (Remove).
3. على السيرفر: `sudo apt remove tailscale`.

</div>

## English

Time: about 20 minutes.

> **The idea:** a private network between your devices (phone, laptop, server), as if they were all in the same house, **without opening a single port on the router**. Traffic is encrypted with WireGuard. Steps and prices checked on Tailscale's official pages on 22 December 2026. We use it with the [Oracle server](../oracle/README.md#english) and its [three apps](../oracle-apps/README.md#english).

### What you need before you start

- A Google, Microsoft, GitHub or Apple account: Tailscale has no password of its own, you sign in with one of these.
- **Turn on two-step verification on that account first.** Whoever gets into it gets into your network.
- A server (Linux) or any device you want to reach, and your phone.

### Steps

**1. Create the network.** Sign up at [login.tailscale.com](https://login.tailscale.com/start) with the account you chose.

**2. Install it on the server** ([official guide](https://tailscale.com/kb/1031/install-linux)):

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

It prints a link; open it and sign in with the same account.

**3. Install the app on your phone and laptop** from the [download page](https://tailscale.com/download) (iOS, Android, Windows, macOS, Linux) and sign in with the same account.

**4. Open the admin console** ([Machines](https://login.tailscale.com/admin/machines)): your devices are listed, each with an address starting with `100.`.

**5. Try it away from home.** Turn off Wi-Fi on the phone, turn Tailscale on, and open an app on the server by its address, e.g. `http://100.x.y.z:2283` for Immich.

**6. Names instead of numbers.** Turn on **MagicDNS** on the [DNS page](https://login.tailscale.com/admin/dns) and type `http://homeserver:2283` instead.

**7. Keep the server signed in.** Devices must sign in again from time to time ([key expiry](https://tailscale.com/kb/1028/key-expiry)). For the server only: in Machines, open the server's menu (...) and choose **Disable key expiry**. Leave your phone and laptop as they are.

### What it really costs

- The Personal plan: free, up to 6 users and unlimited devices, per the [pricing page](https://tailscale.com/pricing) today.
- No open ports, no static IP, no domain needed.

### Watch out

- **The account lives with a company.** Your traffic goes directly between your devices, encrypted, but whoever holds your login can add a device to your network. Two-step verification on that login is not optional.
- **Sometimes traffic takes a slower path.** When two devices can't connect directly, traffic is relayed through Tailscale's DERP servers, still encrypted but slower. `tailscale status` shows it.

### How to undo it

1. On each device: `sudo tailscale logout` (or Log out in the app).
2. In Machines, remove the devices.
3. On the server: `sudo apt remove tailscale`.
