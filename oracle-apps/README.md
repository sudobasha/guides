# ثلاثة برامج على سيرفر Oracle المجاني | Three apps on the free Oracle server

[العربية](#العربية) · [English](#english) · [كل الشروحات | All guides](../README.md)

## العربية

<div dir="rtl">

الوقت: نحو ساعة ونصف. نبدأ من حيث انتهى [شرح السيرفر المجاني](../oracle/README.md): سيرفر Ubuntu يعمل، وعليه Docker وTailscale.

> **الفكرة:** ثلاثة برامج تحتاج إليها كل يوم، تصل إليها من أي مكان، **دون فتح أي منفذ على الإنترنت**. كل الاتصال يمر عبر Tailscale، فلا يراها إلا أجهزتك. راجعنا الأوامر على الصفحات الرسمية في 22 ديسمبر 2026.

### ما تحتاج إليه قبل أن تبدأ

- سيرفر أوراكل من [الشرح السابق](../oracle/README.md)، وعليه Docker.
- حساب [Tailscale](https://tailscale.com/) مجاني، والتطبيق على السيرفر وعلى موبايلك وجهازك.
- البرامج الثلاثة تدعم معالجات Arm، والذاكرة (12 جيجابايت) تكفيها بفارق كبير.

### الخطوة 0: جهّز Tailscale

1. على السيرفر: `sudo tailscale up` (إن لم تكن فعلت).
2. من صفحة [DNS في لوحة Tailscale](https://login.tailscale.com/admin/dns): فعّل **MagicDNS**، ثم فعّل **HTTPS Certificates**.
3. اعرف عنوان السيرفر داخل Tailscale واسمه:

<div dir="ltr">

```bash
tailscale ip -4          # مثل 100.x.y.z
tailscale status         # الاسم، مثل oracle
```

</div>

سنكتب العنوان مكان `TS-IP` واسم السيرفر الكامل مكان `oracle.TAILNET.ts.net` (تجده في لوحة Tailscale تحت Machines).

### 1. Vaultwarden: خزنة كلمات المرور

برنامج متوافق مع تطبيقات Bitwarden الرسمية على الموبايل والمتصفح والكمبيوتر.

<div dir="ltr">

```bash
mkdir -p ~/vaultwarden && cd ~/vaultwarden
cat > compose.yml <<'EOF'
services:
  vaultwarden:
    image: vaultwarden/server:latest
    restart: unless-stopped
    environment:
      DOMAIN: "https://oracle.TAILNET.ts.net"
      SIGNUPS_ALLOWED: "true"
    volumes:
      - ./data:/data
    ports:
      - "127.0.0.1:8080:80"
EOF
docker compose up -d
sudo tailscale serve --bg 8080
```

</div>

- `127.0.0.1` يعني أن البرنامج لا يُرى من الإنترنت. و`tailscale serve` ينشره لأجهزتك فقط، مع HTTPS حقيقي (تطبيقات Bitwarden ترفض الاتصال دونه).
- افتح `https://oracle.TAILNET.ts.net` من جهاز عليه Tailscale، وأنشئ حسابك بكلمة مرور رئيسية قوية تحفظها جيدًا.
- **بعدها مباشرة أغلق التسجيل:** غيّر `SIGNUPS_ALLOWED` إلى `"false"` ثم `docker compose up -d`.
- في تطبيق Bitwarden: عند تسجيل الدخول اختر الخادم **Self-hosted** وضع العنوان نفسه.

### 2. AdGuard Home: إعلانات أقل على موبايلك، حتى خارج البيت

<div dir="ltr">

```bash
mkdir -p ~/adguard && cd ~/adguard
cat > compose.yml <<'EOF'
services:
  adguardhome:
    image: adguard/adguardhome:latest
    restart: unless-stopped
    volumes:
      - ./work:/opt/adguardhome/work
      - ./conf:/opt/adguardhome/conf
    ports:
      - "TS-IP:53:53/tcp"
      - "TS-IP:53:53/udp"
      - "TS-IP:3000:3000/tcp"
EOF
docker compose up -d
```

</div>

- ربطنا المنافذ بعنوان Tailscale فقط (`TS-IP`)، فلا يصل إلى البرنامج أحد من الإنترنت. وهذا يتجنب أيضًا تعارض المنفذ 53 مع `systemd-resolved` في Ubuntu.
- افتح `http://TS-IP:3000` وأكمل الإعداد: اترك الواجهات على All interfaces (داخل الحاوية)، واجعل لوحة الإدارة على المنفذ 3000، وأنشئ اسم مستخدم وكلمة مرور.
- في [صفحة DNS بلوحة Tailscale](https://login.tailscale.com/admin/dns): تحت **Global nameservers** اختر Add nameserver ثم Custom، وضع `TS-IP`، ثم فعّل **Override DNS servers**.
- الآن كل جهاز يعمل عليه Tailscale يسأل AdGuard عن العناوين، في البيت أو على باقة الموبايل.

**انتبه بعد إعادة تشغيل السيرفر:** قد يبدأ Docker قبل أن يحصل السيرفر على عنوان Tailscale، فلا يعمل AdGuard. الحل: أضف هذا السطر إلى `crontab -e`:

<div dir="ltr">

```
@reboot sleep 60 && cd ~/adguard && docker compose up -d
```

</div>

وإذا توقف AdGuard لأي سبب، فأوقف Tailscale على الموبايل مؤقتًا ليعود الإنترنت، أو أطفئ Override DNS servers.

### 3. نسخة ليلية مشفّرة من ملفات بيتك

نستخدم [restic](https://restic.net/): يعمل على جهازك في البيت (Linux أو macOS أو Windows)، ويرسل النسخة إلى السيرفر عبر SSH داخل Tailscale. لا يحتاج السيرفر إلى أي برنامج إضافي. وrestic يشفّر النسخة دائمًا، فلا يقرأ ملفاتك من يصل إلى السيرفر دون كلمة مرورها.

على جهازك في البيت (مثال Linux):

<div dir="ltr">

```bash
sudo apt install restic
echo 'كلمة-مرور-طويلة-للنسخ' > ~/.restic-pass && chmod 600 ~/.restic-pass
export RESTIC_REPOSITORY=sftp:ubuntu@oracle:backup RESTIC_PASSWORD_FILE=~/.restic-pass
restic init
restic backup ~/Documents ~/Pictures
```

</div>

- `oracle` هو اسم السيرفر في Tailscale، والمفتاح هو نفسه من الشرح السابق (أضف `IdentityFile ~/.ssh/oracle` تحت `Host oracle` في `~/.ssh/config`).
- **احفظ كلمة مرور النسخ في مكان آخر** (في Vaultwarden مثلًا، ونسخة ورقية). من دونها لا يمكن استرجاع أي شيء.

اجعلها كل ليلة الساعة 3 (`crontab -e`)، مع حذف القديم: آخر 7 أيام و4 أسابيع:

<div dir="ltr">

```
0 3 * * * RESTIC_REPOSITORY=sftp:ubuntu@oracle:backup RESTIC_PASSWORD_FILE=$HOME/.restic-pass restic backup $HOME/Documents $HOME/Pictures && RESTIC_REPOSITORY=sftp:ubuntu@oracle:backup RESTIC_PASSWORD_FILE=$HOME/.restic-pass restic forget --keep-daily 7 --keep-weekly 4 --prune
```

</div>

**جرّب الاسترجاع مرة واحدة على الأقل.** النسخة التي لم تجرّب استرجاعها ليست نسخة:

<div dir="ltr">

```bash
restic restore latest --target /tmp/restore-test
```

</div>

المساحة: المجموع المجاني 200 جيجابايت، منها قرص التشغيل. كبّر قرص التشغيل أو أضف Block Volume، بشرط ألا يتجاوز المجموع 200.

### التكلفة الحقيقية

- البرامج الثلاثة وTailscale (الخطة الشخصية): مجانية.
- السيرفر: مجاني ما دمت داخل حدود أوراكل. والبرامج التي تعمل فعلًا تبعد السيرفر عن حد "الخمول".
- وقتك: حدّث البرامج كل شهر تقريبًا: `docker compose pull && docker compose up -d` في كل مجلد.

### ما الذي قد لا ينجح؟

- **تطبيق Bitwarden يرفض الاتصال:** غالبًا لأن العنوان `http` وليس `https`. استخدم عنوان `ts.net` من `tailscale serve`، لا العنوان الرقمي.
- **انقطع الإنترنت على الموبايل بعد تفعيل AdGuard:** السيرفر أو AdGuard متوقف. راجع "انتبه بعد إعادة تشغيل السيرفر" أعلاه.
- **`restic` يطلب كلمة مرور SSH:** المفتاح غير مضبوط في `~/.ssh/config`. جرّب `ssh oracle` أولًا حتى يدخل دون سؤال.

### كيف تتراجع؟

1. Vaultwarden: صدّر خزنتك من التطبيق (Export vault) قبل أي شيء، ثم `docker compose down` واحذف المجلد.
2. AdGuard: أطفئ Override DNS servers واحذف العنوان من Tailscale **أولًا**، ثم `docker compose down`.
3. النسخ: احذف سطر cron، وتأكد أن ملفاتك عندك، ثم احذف المجلد `backup` من السيرفر.
4. `sudo tailscale serve reset` يوقف نشر Vaultwarden.

</div>

## English

Time: about an hour and a half. We start where the [free server guide](../oracle/README.md#english) ends: an Ubuntu server running, with Docker and Tailscale.

> **The idea:** three apps you use every day, reachable from anywhere, **without opening a single port to the internet**. Everything goes over Tailscale, so only your devices see them. Commands checked against the official pages on 22 December 2026.

### What you need before you start

- The Oracle server from the [previous guide](../oracle/README.md#english), with Docker.
- A free [Tailscale](https://tailscale.com/) account, with the app on the server, your phone and your computer.
- All three apps support Arm, and 12 GB of memory is far more than they need.

### Step 0: set up Tailscale

1. On the server: `sudo tailscale up` (if you haven't).
2. On the [DNS page of the Tailscale admin console](https://login.tailscale.com/admin/dns): turn on **MagicDNS**, then **HTTPS Certificates**.
3. Find the server's Tailscale address and name:

```bash
tailscale ip -4          # like 100.x.y.z
tailscale status         # the name, like oracle
```

Below, put the address in place of `TS-IP` and the full name in place of `oracle.TAILNET.ts.net` (shown under Machines in the admin console).

### 1. Vaultwarden: a password vault

Works with the official Bitwarden apps on phone, browser and desktop.

```bash
mkdir -p ~/vaultwarden && cd ~/vaultwarden
cat > compose.yml <<'EOF'
services:
  vaultwarden:
    image: vaultwarden/server:latest
    restart: unless-stopped
    environment:
      DOMAIN: "https://oracle.TAILNET.ts.net"
      SIGNUPS_ALLOWED: "true"
    volumes:
      - ./data:/data
    ports:
      - "127.0.0.1:8080:80"
EOF
docker compose up -d
sudo tailscale serve --bg 8080
```

- `127.0.0.1` keeps the app off the internet. `tailscale serve` shares it with your devices only, with real HTTPS (the Bitwarden apps refuse to connect without it).
- Open `https://oracle.TAILNET.ts.net` from a device on Tailscale and create your account with a strong master password you will not forget.
- **Right after that, close sign-ups:** set `SIGNUPS_ALLOWED` to `"false"` and run `docker compose up -d`.
- In the Bitwarden app: at login choose **Self-hosted** and enter the same address.

### 2. AdGuard Home: fewer ads on your phone, even away from home

```bash
mkdir -p ~/adguard && cd ~/adguard
cat > compose.yml <<'EOF'
services:
  adguardhome:
    image: adguard/adguardhome:latest
    restart: unless-stopped
    volumes:
      - ./work:/opt/adguardhome/work
      - ./conf:/opt/adguardhome/conf
    ports:
      - "TS-IP:53:53/tcp"
      - "TS-IP:53:53/udp"
      - "TS-IP:3000:3000/tcp"
EOF
docker compose up -d
```

- The ports are bound to the Tailscale address only (`TS-IP`), so nobody on the internet reaches it. This also avoids the port 53 clash with Ubuntu's `systemd-resolved`.
- Open `http://TS-IP:3000` and finish the setup: leave the interfaces on All interfaces (inside the container), keep the admin panel on port 3000, and set a username and password.
- On the [Tailscale DNS page](https://login.tailscale.com/admin/dns): under **Global nameservers**, Add nameserver, Custom, enter `TS-IP`, then turn on **Override DNS servers**.
- Every device running Tailscale now asks AdGuard for addresses, at home or on mobile data.

**Watch out after a server reboot:** Docker may start before the server has its Tailscale address, and AdGuard won't come up. Add this line with `crontab -e`:

```
@reboot sleep 60 && cd ~/adguard && docker compose up -d
```

If AdGuard ever stops, turn Tailscale off on the phone for a moment to get the internet back, or turn off Override DNS servers.

### 3. A nightly encrypted copy of your home files

We use [restic](https://restic.net/): it runs on your computer at home (Linux, macOS or Windows) and sends the copy to the server over SSH inside Tailscale. The server needs nothing extra. restic always encrypts, so someone who gets into the server cannot read your files without the backup password.

On your computer at home (Linux example):

```bash
sudo apt install restic
echo 'a-long-backup-password' > ~/.restic-pass && chmod 600 ~/.restic-pass
export RESTIC_REPOSITORY=sftp:ubuntu@oracle:backup RESTIC_PASSWORD_FILE=~/.restic-pass
restic init
restic backup ~/Documents ~/Pictures
```

- `oracle` is the server's Tailscale name, and the key is the one from the previous guide (add `IdentityFile ~/.ssh/oracle` under `Host oracle` in `~/.ssh/config`).
- **Keep the backup password somewhere else too** (in Vaultwarden, and on paper). Without it nothing can be restored.

Run it every night at 3 (`crontab -e`) and drop old copies, keeping 7 days and 4 weeks:

```
0 3 * * * RESTIC_REPOSITORY=sftp:ubuntu@oracle:backup RESTIC_PASSWORD_FILE=$HOME/.restic-pass restic backup $HOME/Documents $HOME/Pictures && RESTIC_REPOSITORY=sftp:ubuntu@oracle:backup RESTIC_PASSWORD_FILE=$HOME/.restic-pass restic forget --keep-daily 7 --keep-weekly 4 --prune
```

**Test a restore at least once.** A backup you have never restored is not a backup:

```bash
restic restore latest --target /tmp/restore-test
```

Space: the free total is 200 GB, boot volume included. Grow the boot volume or add a block volume, keeping the total within 200 GB.

### What it really costs

- The three apps and Tailscale (Personal plan): free.
- The server: free while you stay inside Oracle's limits. Apps that actually run keep it away from the "idle" line.
- Your time: update about once a month with `docker compose pull && docker compose up -d` in each folder.

### What might not work

- **The Bitwarden app refuses to connect:** usually the address is `http`, not `https`. Use the `ts.net` address from `tailscale serve`, not the IP.
- **No internet on the phone after turning on AdGuard:** the server or AdGuard is down. See "Watch out after a server reboot" above.
- **`restic` asks for an SSH password:** the key isn't set in `~/.ssh/config`. Get `ssh oracle` to log in without a prompt first.

### How to undo it

1. Vaultwarden: export your vault from the app (Export vault) first, then `docker compose down` and delete the folder.
2. AdGuard: turn off Override DNS servers and remove the nameserver in Tailscale **first**, then `docker compose down`.
3. Backups: remove the cron line, make sure your files are with you, then delete the `backup` folder on the server.
4. `sudo tailscale serve reset` stops sharing Vaultwarden.
