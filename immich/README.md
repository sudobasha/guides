# من Google Photos إلى Immich | Google Photos to Immich

[العربية](#العربية) · [English](#english) · [كل الشروحات | All guides](../README.md)

## العربية

<div dir="rtl">

الوقت: نحو ساعة عمل منك، ثم انتظار تصدير جوجل ورفع الصور.

> **ما الذي جرّبناه؟** شغّلنا Immich بالإصدار 3.4.2 بصور وهمية. الخطوات هنا مكتوبة من التوثيق الرسمي للإصدار 4.0.0 الصادر في 18 ديسمبر 2026، ولم نجرّبها بعد على هذا الإصدار. وأداة النقل immich-go تذكر دعمها للإصدارين 2 و3، ولا تذكر الإصدار 4 حتى الآن. لذلك ابدأ بالتجربة الموضحة في الخطوة 5، ولا تحذف شيئًا من جوجل قبل الخطوة 7.

### ما تحتاج إليه قبل أن تبدأ

- جهاز يعمل بنظام Linux 64-bit (مثل Ubuntu أو Debian). يمكن استخدام Windows أو macOS، لكن Immich لا ينصح بهما.
- ذاكرة 6 جيجابايت على الأقل، والأفضل 8. ومعالج بنواتين على الأقل، والأفضل 4.
- مساحة تتسع لصورك مع زيادة 10 إلى 20%، ومساحة مؤقتة لملفات جوجل المضغوطة.
- قاعدة البيانات على قرص داخلي، ويفضّل SSD، وليس على قرص عبر الشبكة.
- قرص ثانٍ للنسخة الاحتياطية.
- [Docker Engine مع Docker Compose](https://docs.docker.com/engine/install/) من الموقع الرسمي.

### الخطوات

**1. اطلب صورك من جوجل.** افتح [takeout.google.com](https://takeout.google.com)، وألغِ تحديد كل الخدمات ثم اختر Google Photos فقط. اختر نوع الملف zip والحجم 50GB. قد يستغرق التجهيز من دقائق إلى أيام. نزّل **كل** الأجزاء فورًا، فالملفات متاحة نحو 7 أيام فقط.

**2. نزّل ملفات Immich** على جهازك:

<div dir="ltr">

```bash
mkdir immich-app
cd immich-app
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
```

</div>

**3. عدّل الإعدادات.** افتح ملف <code dir="ltr">.env</code> وغيّر هذه القيم فقط. اختر كلمة مرور خاصة بك من حروف إنجليزية وأرقام دون رموز، وضع منطقتك الزمنية بعد حذف علامة # من أول سطر TZ:

<div dir="ltr">

```ini
UPLOAD_LOCATION=./library
DB_DATA_LOCATION=./postgres
TZ=Africa/Cairo
DB_PASSWORD=ChangeMe123
```

</div>

`UPLOAD_LOCATION` هو مكان الصور. يمكنك وضع مسار قرص كبير.

**4. شغّل البرنامج:**

<div dir="ltr">

```bash
docker compose up -d
docker compose ps
```

</div>

افتح `http://SERVER-IP:2283` من المتصفح، مع وضع عنوان جهازك داخل الشبكة مكان `SERVER-IP`. اضغط Getting Started وأنشئ حسابك. أول حساب هو حساب المدير، فأنشئه فورًا.

**5. انقل صور جوجل.** نستخدم [immich-go](https://github.com/simulot/immich-go)، وهي أداة مجانية من المجتمع وليست من فريق Immich. ميزتها أنها تقرأ ملفات جوجل المرافقة للصور، فتحافظ على التواريخ والألبومات.

- نزّل الملف المناسب لجهازك من [صفحة الإصدارات](https://github.com/simulot/immich-go/releases/latest)، ثم فك الضغط. على Linux بمعالج Intel أو AMD:

<div dir="ltr">

```bash
tar -xzf immich-go_Linux_x86_64.tar.gz
```

</div>

- في Immich افتح Account Settings ثم API Keys ثم New API Key. اختر [الصلاحيات المذكورة في توثيق الأداة](https://github.com/simulot/immich-go/blob/main/docs/installation.md#api-permissions). انسخ المفتاح ولا تشاركه مع أحد.
- جرّب أولًا دون رفع أي شيء:

<div dir="ltr">

```bash
./immich-go upload from-google-photos --dry-run \
  --server=http://SERVER-IP:2283 --api-key=YOUR-KEY \
  /path/to/takeout-*.zip
```

</div>

- إذا بدت النتيجة سليمة، فنفّذ النقل مع **كل الأجزاء في أمر واحد**:

<div dir="ltr">

```bash
./immich-go upload from-google-photos \
  --server=http://SERVER-IP:2283 --api-key=YOUR-KEY \
  /path/to/takeout-*.zip
```

</div>

إذا ظهر خطأ عن إصدار الخادم، فتوقف وراجع صفحة الأداة. صورك ما زالت في جوجل. وبعد انتهاء النقل احذف المفتاح من API Keys.

**6. فعّل النسخ من الهاتف.** نزّل تطبيق Immich من [App Store](https://apps.apple.com/us/app/immich/id1613945652) أو [Google Play](https://play.google.com/store/apps/details?id=app.alextran.immich). اكتب عنوان الخادم نفسه، ثم اضغط رمز السحابة واختر الألبومات واضغط Enable Backup. الرفع يكون عبر Wi-Fi فقط ما لم تغيّر الإعداد.

**7. تأكد، ثم خذ نسخة احتياطية.** قارن عدد الصور، وافتح صورًا وفيديوهات من سنوات مختلفة، وراجع الألبومات. ثم من Administration افتح Job Queues واضغط Create job واختر Create Database Dump. بعد انتهائه انسخ كل شيء إلى القرص الثاني (غيّر المسار حسب جهازك، وإذا غيّرت `UPLOAD_LOCATION` فضع مكانه بدل `library`):

<div dir="ltr">

```bash
docker compose stop immich-server
sudo rsync -a ./library docker-compose.yml .env /mnt/backup/immich/
docker compose start immich-server
```

</div>

النسخة التلقائية داخل Immich تحفظ البيانات فقط، **لا الصور**. وهذا الملف المنسوخ يحتوي على كلمة مرور، فاحفظ القرص في مكان آمن. والأفضل نسخة ثالثة خارج البيت.

**8. لا تتعجل الحذف من جوجل.** انتظر أسابيع حتى تطمئن. الحذف من Google Photos قد يحذف الصورة من هاتفك المتصل أيضًا، وتبقى الصور المحذوفة المنسوخة احتياطيًا في السلة 30 يومًا ثم تُحذف نهائيًا.

### التحديث

اقرأ [ملاحظات الإصدار](https://github.com/immich-app/immich/releases) وخذ نسخة احتياطية وحدّث تطبيق الهاتف أولًا. ثم:

<div dir="ltr">

```bash
docker compose pull && docker compose up -d
```

</div>

الرجوع إلى إصدار أقدم غير مدعوم. وإذا كنت تستخدم الإصدار 3 الآن، فاتبع [دليل الانتقال الرسمي](https://immich.app/blog/v4-migration) أولًا.

### الوصول من خارج البيت

لا تفتح المنفذ 2283 على الإنترنت مباشرة. استخدم VPN مثل WireGuard أو Tailscale. [الشرح الرسمي](https://docs.immich.app/guides/remote-access).

### التكلفة الحقيقية

- البرنامج: مجاني ومفتوح المصدر. يوجد مفتاح دعم اختياري لا يفتح أي ميزة إضافية.
- الكهرباء: جهاز يستهلك 10 واط طوال الوقت يستخدم نحو 88 كيلوواط ساعة في السنة. اضربها في سعر الكيلوواط عندك.
- الأقراص: قرص للصور وقرص للنسخة الاحتياطية.
- وقتك: التحديثات والنسخ الاحتياطي أصبحت مسؤوليتك.

### ما الذي لم ينجح معنا؟

عند تشغيل نسختنا التجريبية رفض Docker إنشاء الشبكة:

<div dir="ltr">

```text
all predefined address pools have been fully subnetted
```

</div>

السبب: على الجهاز مشاريع Docker كثيرة استهلكت نطاقات الشبكة التلقائية. الحل: حددنا نطاقًا بأنفسنا في آخر ملف `docker-compose.yml`. اختر نطاقًا لا تستخدمه شبكتك:

<div dir="ltr">

```yaml
networks:
  default:
    ipam:
      config:
        - subnet: 10.213.0.0/24
```

</div>

### كيف تتراجع؟

1. أوقف النسخ من تطبيق الهاتف.
2. نزّل صورك من Immich أو انسخها من قرصك، وتأكد أنها تفتح. الملفات الأصلية محفوظة كما هي داخل مجلد `library`.
3. أوقف البرنامج. هذا الأمر لا يحذف صورك:

<div dir="ltr">

```bash
docker compose down
```

</div>

4. احذف مجلد `immich-app` فقط بعد التأكد أن لديك نسخة أخرى. هذا الحذف نهائي.

وإذا لم تحذف صورك من جوجل، فهي ما زالت هناك كما كانت.

</div>

## English

Time: about an hour of your own work, plus waiting for Google's export and the upload.

> **What did we test?** We ran Immich 3.4.2 with made-up photos. The steps here are written from the official docs for version 4.0.0, released on 18 December 2026, and we haven't tried them on that version yet. The import tool, immich-go, lists support for versions 2 and 3, but not 4 so far. So start with the dry run in step 5, and delete nothing from Google before step 7.

### What you need before you start

- A computer running 64-bit Linux (such as Ubuntu or Debian). Windows and macOS can work, but Immich advises against them.
- At least 6 GB of RAM, ideally 8. At least 2 CPU cores, ideally 4.
- Space for your photos plus 10 to 20%, and temporary space for Google's zip files.
- The database on an internal drive, ideally an SSD, never on a network drive.
- A second drive for the backup.
- [Docker Engine with Docker Compose](https://docs.docker.com/engine/install/) from the official site.

### Steps

**1. Ask Google for your photos.** Open [takeout.google.com](https://takeout.google.com), deselect everything, then pick only Google Photos. Choose zip files and the 50GB size. It can take from minutes to days. Download **every** part right away: the files are only available for about 7 days.

**2. Download the Immich files** on your machine:

```bash
mkdir immich-app
cd immich-app
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
```

**3. Edit the settings.** Open the `.env` file and change only these values. Pick your own password using English letters and numbers, no symbols, and set your time zone, removing the # at the start of the TZ line:

```ini
UPLOAD_LOCATION=./library
DB_DATA_LOCATION=./postgres
TZ=Africa/Cairo
DB_PASSWORD=ChangeMe123
```

`UPLOAD_LOCATION` is where the photos go. It can be a path on a large drive.

**4. Start it:**

```bash
docker compose up -d
docker compose ps
```

Open `http://SERVER-IP:2283` in a browser, replacing `SERVER-IP` with your machine's address on your home network. Click Getting Started and create your account. The first account is the admin, so create it right away.

**5. Move your Google photos.** We use [immich-go](https://github.com/simulot/immich-go), a free community tool that isn't made by the Immich team. It reads the data files Google puts next to your photos, so dates and albums are kept.

- Download the file for your system from the [releases page](https://github.com/simulot/immich-go/releases/latest) and extract it. On Linux with an Intel or AMD processor:

```bash
tar -xzf immich-go_Linux_x86_64.tar.gz
```

- In Immich, open Account Settings, then API Keys, then New API Key. Pick the [permissions listed in the tool's docs](https://github.com/simulot/immich-go/blob/main/docs/installation.md#api-permissions). Copy the key and share it with nobody.
- Try it first without uploading anything:

```bash
./immich-go upload from-google-photos --dry-run \
  --server=http://SERVER-IP:2283 --api-key=YOUR-KEY \
  /path/to/takeout-*.zip
```

- If the result looks right, run the import with **all parts in one command**:

```bash
./immich-go upload from-google-photos \
  --server=http://SERVER-IP:2283 --api-key=YOUR-KEY \
  /path/to/takeout-*.zip
```

If you get an error about the server version, stop and check the tool's page. Your photos are still in Google. When the import is finished, delete the key from API Keys.

**6. Turn on phone backup.** Get the Immich app from the [App Store](https://apps.apple.com/us/app/immich/id1613945652) or [Google Play](https://play.google.com/store/apps/details?id=app.alextran.immich). Enter the same server address, tap the cloud icon, choose your albums and tap Enable Backup. It uploads on Wi-Fi only unless you change that setting.

**7. Check, then back up.** Compare the number of photos, open photos and videos from different years, and look through your albums. Then, under Administration, open Job Queues, click Create job and choose Create Database Dump. When it finishes, copy everything to the second drive (change the path to yours, and if you changed `UPLOAD_LOCATION`, use that instead of `library`):

```bash
docker compose stop immich-server
sudo rsync -a ./library docker-compose.yml .env /mnt/backup/immich/
docker compose start immich-server
```

Immich's automatic backup saves only its data, **not your photos**. This copy includes a file with a password, so keep the drive somewhere safe. A third copy outside your home is better still.

**8. Don't rush to delete from Google.** Give it a few weeks. Deleting from Google Photos can also remove the photo from your synced phone. Deleted photos that were backed up stay in the trash for 30 days, then they're gone for good.

### Updating

Read the [release notes](https://github.com/immich-app/immich/releases), make a backup and update the phone app first. Then:

```bash
docker compose pull && docker compose up -d
```

Going back to an older version isn't supported. If you're on version 3 now, follow the [official migration guide](https://immich.app/blog/v4-migration) first.

### Access from outside your home

Don't open port 2283 straight to the internet. Use a VPN such as WireGuard or Tailscale. [Official guide](https://docs.immich.app/guides/remote-access).

### What it really costs

- Software: free and open source. There's an optional supporter key that unlocks no extra features.
- Electricity: a machine drawing 10 watts all the time uses about 88 kWh a year. Multiply that by your price per kWh.
- Drives: one for the photos and one for the backup.
- Your time: updates and backups are now your job.

### What didn't work for us

When we started our demo copy, Docker refused to create its network:

```text
all predefined address pools have been fully subnetted
```

The cause: that machine has many Docker projects, and they had used up the automatic network ranges. The fix: we set a range ourselves at the end of `docker-compose.yml`. Pick one your network doesn't use:

```yaml
networks:
  default:
    ipam:
      config:
        - subnet: 10.213.0.0/24
```

### How to undo it

1. Turn off backup in the phone app.
2. Download your photos from Immich or copy them from your drive, and check that they open. The original files are kept unchanged inside the `library` folder.
3. Stop the program. This command doesn't delete your photos:

```bash
docker compose down
```

4. Delete the `immich-app` folder only once you're sure you have another copy. That deletion is permanent.

If you didn't delete your photos from Google, they're still there as before.
