# سيرفر مجاني من Oracle Cloud | A free Oracle Cloud server

[العربية](#العربية) · [English](#english) · [كل الشروحات | All guides](../README.md)

## العربية

<div dir="rtl">

الوقت: نحو ساعة، وقد يطول إذا لم تجد سعة متاحة في منطقتك.

> **ما الذي جرّبناه؟** عندنا سيرفر من هذا النوع يحفظ نسخة ليلية من ملفات خادمنا المنزلي. الأرقام هنا من [صفحة أوراكل الرسمية](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) كما قرأناها في 21 ديسمبر 2026. أوراكل تغيّر الحدود دون إعلان واضح، فراجع الصفحة قبل أن تبدأ.

### ماذا تحصل عليه مجانًا؟

- معالج Ampere من نوع Arm: نواتان (2 OCPU) وذاكرة 12 جيجابايت إجمالًا. يمكنك جعلها سيرفرًا واحدًا، أو سيرفرين بنواة و6 جيجابايت لكل منهما.
- تخزين 200 جيجابايت إجمالًا، منها قرص التشغيل (50 جيجابايت افتراضيًا).
- خمس نسخ احتياطية للأقراص.
- 10 تيرابايت شهريًا من البيانات الخارجة.

رقم 24 جيجابايت المنتشر في المقالات والفيديوهات القديمة لم يعد صحيحًا.

### ما تحتاج إليه قبل أن تبدأ

- بريد إلكتروني ورقم هاتف.
- بطاقة ائتمان باسمك. تقول أوراكل إنها لا تخصم منها شيئًا إلا إذا رقّيت حسابك إلى حساب مدفوع.
- حساب واحد لكل شخص.
- جهازك الذي ستتصل منه، وعليه برنامج SSH (موجود في Linux وmacOS وWindows 10 فما بعده).

### الخطوات

**1. اختر المنطقة الرئيسية بعناية.** سجّل من [oracle.com/cloud/free](https://www.oracle.com/cloud/free/). أثناء التسجيل تختار المنطقة الرئيسية (Home Region)، ولا يمكنك إنشاء السيرفر المجاني إلا فيها. اختر منطقة قريبة منك.

**2. أنشئ مفتاح دخول** على جهازك:

<div dir="ltr">

```bash
ssh-keygen -t ed25519 -f ~/.ssh/oracle
cat ~/.ssh/oracle.pub
```

</div>

انسخ السطر الذي يظهر، فهو المفتاح العام. أما الملف `~/.ssh/oracle` فلا تشاركه مع أحد.

**3. أنشئ السيرفر.** من القائمة افتح Compute ثم Instances ثم Create instance:

- Image: اختر Ubuntu.
- Shape: اضغط Change shape واختر Ampere ثم `VM.Standard.A1.Flex`، وحدد 2 OCPU و12 GB.
- Add SSH keys: اختر Paste public keys والصق المفتاح العام.
- Boot volume: يمكنك تكبيره، بشرط ألا يتجاوز مجموع أقراصك 200 جيجابايت.

ثم اضغط Create وانتظر حتى تصبح الحالة Running، وانسخ Public IP address.

**4. إذا ظهر Out of host capacity.** معناه أن السعة المجانية في منطقتك ممتلئة مؤقتًا. أوراكل تنصح بتجربة Availability Domain آخر، أو الانتظار ثم المحاولة مرة أخرى.

**5. ادخل إلى السيرفر:**

<div dir="ltr">

```bash
ssh -i ~/.ssh/oracle ubuntu@PUBLIC-IP
sudo apt update && sudo apt upgrade -y
```

</div>

ضع العنوان الذي نسخته مكان `PUBLIC-IP`.

**6. ثبّت Docker** من [الشرح الرسمي لـ Ubuntu](https://docs.docker.com/engine/install/ubuntu/). اختر برامج تدعم Arm (تجد ذلك في صفحة البرنامج على Docker Hub تحت `arm64`).

**7. لا تفتح المنافذ على الإنترنت.** بدل فتح منافذ البرامج، اربط السيرفر بأجهزتك عبر VPN مثل [Tailscale](https://tailscale.com/kb/1031/install-linux):

<div dir="ltr">

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

</div>

بعدها تصل إلى برامجك من أجهزتك فقط. وإذا كان لا بد من فتح منفذ، فافتحه في Security List في أوراكل وفي جدار الحماية داخل Ubuntu معًا، مع اتصال مشفّر (HTTPS) وتسجيل دخول.

**8. احتفظ بنسخة خارج أوراكل.** النسخ الاحتياطية المجانية داخل أوراكل مفيدة، لكنها في الحساب نفسه. إذا أُغلق الحساب أو حُذف السيرفر فقد تذهب معه. انسخ بياناتك المهمة إلى جهاز في بيتك أو خدمة أخرى.

### انتبه: السيرفر الخامل قد يُسترد

تقول أوراكل إنها قد تسترد السيرفر المجاني إذا كان خلال 7 أيام:

- استخدام المعالج أقل من 20% (في أعلى 95% من القراءات)،
- واستخدام الشبكة أقل من 20%،
- واستخدام الذاكرة أقل من 20% (لسيرفرات Ampere).

السيرفر الذي يشغّل برامج تستخدمها فعلًا أبعد عن هذا الحد. وفي كل الأحوال لا تجعله النسخة الوحيدة من بياناتك.

### التكلفة الحقيقية

- السيرفر: مجاني ما دمت داخل الحدود أعلاه.
- البطاقة: لا تُخصم منها إلا إذا رقّيت الحساب. وإذا رقّيته، فكل ما يتجاوز الحدود المجانية يُحسب عليك.
- وقتك: التحديثات والحماية والنسخ الاحتياطي مسؤوليتك.

### ما الذي لم ينجح معنا؟

بنينا خطتنا أول مرة على رقم 24 جيجابايت من مقالات منتشرة. عند المراجعة وجدنا أن الصفحة الرسمية تقول الآن 12 جيجابايت. الحل: نقرأ الصفحة الرسمية في الأسبوع نفسه قبل أي قرار، لا المدونات.

### كيف تتراجع؟

1. انسخ بياناتك من السيرفر إلى جهازك وتأكد أنها تفتح.
2. من Compute ثم Instances اختر السيرفر، ثم Terminate، وفعّل حذف قرص التشغيل (Permanently delete the attached boot volume). هذا الحذف نهائي.
3. إذا أردت إغلاق الحساب نفسه، فاتبع خطوات أوراكل الرسمية لذلك.

</div>

## English

Time: about an hour, longer if your region has no free capacity.

> **What we tested:** we run one of these servers; it keeps a nightly copy of our home server's files. The numbers here come from [Oracle's official page](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) as we read it on 21 December 2026. Oracle changes these limits without much notice, so check the page before you start.

### What you get for free

- An Arm Ampere processor: 2 OCPUs and 12 GB of memory in total, as one server or two servers with 1 OCPU and 6 GB each.
- 200 GB of storage in total, including the boot volume (50 GB by default).
- Five volume backups.
- 10 TB of outbound data a month.

The 24 GB figure in older articles and videos is no longer correct.

### What you need before you start

- An email address and a phone number.
- A credit card in your name. Oracle says it is not charged unless you upgrade to a paid account.
- One account per person.
- The computer you will connect from, with SSH (built into Linux, macOS and Windows 10 or later).

### Steps

**1. Choose your home region carefully.** Sign up at [oracle.com/cloud/free](https://www.oracle.com/cloud/free/). During sign-up you pick a home region, and Always Free servers can only be created there. Pick one near you.

**2. Make a login key** on your computer:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/oracle
cat ~/.ssh/oracle.pub
```

Copy the line it prints; that is the public key. Never share the file `~/.ssh/oracle`.

**3. Create the server.** In the menu open Compute, Instances, Create instance:

- Image: Ubuntu.
- Shape: Change shape, Ampere, `VM.Standard.A1.Flex`, with 2 OCPUs and 12 GB.
- Add SSH keys: Paste public keys, and paste the public key.
- Boot volume: you can make it larger, as long as all your volumes stay within 200 GB.

Click Create, wait until it shows Running, and copy the Public IP address.

**4. If you see "Out of host capacity".** The free capacity in your region is full for now. Oracle suggests another availability domain, or waiting and trying again.

**5. Log in:**

```bash
ssh -i ~/.ssh/oracle ubuntu@PUBLIC-IP
sudo apt update && sudo apt upgrade -y
```

Put the address you copied in place of `PUBLIC-IP`.

**6. Install Docker** from the [official Ubuntu guide](https://docs.docker.com/engine/install/ubuntu/). Choose apps that support Arm (look for `arm64` on the app's Docker Hub page).

**7. Don't open ports to the internet.** Instead, connect the server to your own devices over a VPN such as [Tailscale](https://tailscale.com/kb/1031/install-linux):

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Then only your devices reach your apps. If you must open a port, open it in both Oracle's Security List and Ubuntu's firewall, and put it behind HTTPS and a login.

**8. Keep a copy outside Oracle.** Oracle's free backups are useful, but they live in the same account. If the account is closed or the server deleted, they may go too. Copy what matters to a device at home or another service.

### Watch out: idle servers can be reclaimed

Oracle says it may reclaim an Always Free server when, over 7 days:

- CPU use is under 20% (95th percentile),
- network use is under 20%,
- and memory use is under 20% (Ampere servers).

A server running apps you actually use is further from that line. Either way, never make it the only copy of your data.

### What it really costs

- The server: free while you stay inside the limits above.
- The card: not charged unless you upgrade. Once upgraded, anything beyond the free limits is billed.
- Your time: updates, security and backups are yours.

### What didn't work for us

We first planned around the 24 GB figure from popular articles. On checking, the official page now says 12 GB. The fix: read the official page the same week, before deciding anything, not blogs.

### How to undo it

1. Copy your data from the server to your computer and check that it opens.
2. In Compute, Instances, pick the server, Terminate, and tick "Permanently delete the attached boot volume". This cannot be undone.
3. To close the account itself, follow Oracle's official steps.
