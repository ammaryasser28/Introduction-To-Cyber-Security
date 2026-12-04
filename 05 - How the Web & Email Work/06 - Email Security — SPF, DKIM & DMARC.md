| Topic | Level | Reading Time | Prerequisites |
|---|---|---|---|
| Email Security: SPF, DKIM, and DMARC | Intermediate | ~22 min | How Email Works, basic idea of DNS records and digital signatures |

> **الهدف من الـ Section ده:**  
> هتفهم ليه الإيميل سهل يتزوّر من الأساس، وإزاي التلات تقنيات **SPF** و**DKIM** و**DMARC** بيشتغلوا مع بعض عشان يثبتوا إن الإيميل جاي فعلًا من الدومين اللي بيقول عليه. وهتتعلم تقرا الـ **Email Headers** وتطلع منها نتيجة الفحص، وده أول حاجة بتعملها في تحليل أي إيميل Phishing.

## Learning Objectives

By the end of this section, you will be able to:

- Explain why **SMTP** lets anyone claim any sender address, and the difference between the **envelope sender** and the **header From**.
- Describe how **SPF** checks whether a sending server is allowed to send for a domain, and read an SPF record.
- Describe how **DKIM** uses a digital signature to prove a message came from the domain and was not modified.
- Explain how **DMARC** ties SPF and DKIM to the visible From address through **alignment**, and what the policies none, quarantine, and reject do.
- Read the **Authentication-Results** header of a real email during a phishing investigation.
- Explain what these controls do **not** stop, such as lookalike domains.

## Table of Contents

- [The Root Problem: SMTP Trusts Everyone](#the-root-problem-smtp-trusts-everyone)
- [Two "From" Addresses](#two-from-addresses)
- [SPF: Who Is Allowed to Send](#spf-who-is-allowed-to-send)
- [DKIM: Was It Signed and Unchanged](#dkim-was-it-signed-and-unchanged)
- [DMARC: Tying It to the Visible From](#dmarc-tying-it-to-the-visible-from)
- [How the Three Work Together](#how-the-three-work-together)
- [Reading the Headers in an Investigation](#reading-the-headers-in-an-investigation)
- [What These Controls Do Not Stop](#what-these-controls-do-not-stop)
- [Career Connection](#career-connection)
- [Key Terms Glossary](#key-terms-glossary)
- [Summary](#summary)

## The Root Problem: SMTP Trusts Everyone

الـ **SMTP** اتصمم في الثمانينات لشبكة صغيرة الناس فيها عارفين بعض، فمكانش فيه أي فحص لهوية المرسل. أي Mail Server يقدر يبعت إيميل ويكتب في خانة المرسل أي عنوان، حتى `ceo@yourcompany.com`.

ده بالظبط اللي بيخلي الـ **Email Spoofing** سهل، واللي بيخلي الـ Phishing أنجح طريقة دخول للمهاجمين.

> [!NOTE]
> فكّر في الإيميل زي جواب بالبوسطة: أي حد يقدر يكتب على ظهر الظرف "من: البنك الأهلي". البوسطة مش بتتأكد. التقنيات اللي هنشرحها هي إضافات بتخلّي البنك يقول للعالم "الجوابات اللي جاية مني بتطلع من مكتب البريد ده بس، ومختومة بالختم ده".

## Two "From" Addresses

كل إيميل فيه عنوانين للمرسل، وده مهم جدًا عشان تفهم الفحوصات:

| | Envelope Sender | Header From |
|---|---|---|
| **اسمه التاني** | `MAIL FROM` أو `Return-Path` | `From:` |
| **مين بيشوفه** | الـ Mail Servers بس | **المستخدم**، ده اللي بيظهر في Outlook أو Gmail |
| **بيستخدم في** | توصيل رسائل الـ Bounce لو الإيميل فشل | العرض |
| **ممكن يختلفوا؟** | أيوه، وده بيحصل طبيعي مع خدمات الـ Newsletters | |

```text
Return-Path: <bounce-7731@mailer.example-sender.net>    <- Envelope sender
From: "PayPal Support" <service@paypal.com>             <- What the user sees
```

> [!WARNING]
> المهاجم ممكن يخلي الـ Envelope Sender دومين بتاعه هو (عشان يعدّي فحوصات معينة)، والـ Header From يكتب فيه دومين البنك. المستخدم بيشوف الـ Header From بس.

## SPF: Who Is Allowed to Send

الـ **SPF (Sender Policy Framework)** هو **TXT Record** في الـ DNS بتاع الدومين، بيقول: "دي قايمة الـ Servers المسموحلها تبعت إيميلات باسمي".

### شكل الـ SPF Record

```text
example.com.  TXT  "v=spf1 ip4:203.0.113.10 include:_spf.google.com -all"
```

| الجزء | المعنى |
|---|---|
| `v=spf1` | ده SPF Record، النسخة الأولى |
| `ip4:203.0.113.10` | الـ IP ده مسموحله يبعت |
| `include:_spf.google.com` | وكمان أي Server موجود في الـ SPF بتاع Google (لو الشركة بتستخدم Google Workspace) |
| `-all` | أي Server تاني: **Fail** (ارفض) |

### الـ Qualifier في الآخر

| Qualifier | المعنى | التقييم |
|---|---|---|
| `-all` | Fail: أي حد مش في القايمة مش مسموحله | الأقوى |
| `~all` | SoftFail: مش مسموحله، بس اقبل الإيميل وعلّم عليه | شائع |
| `?all` | Neutral: مش عارف | ضعيف |
| `+all` | أي حد مسموحله | **غلط خطير**، كأن مفيش SPF |

### إزاي الفحص بيحصل

```mermaid
sequenceDiagram
    participant S as Sending Server (IP 198.51.100.7)
    participant R as Receiving Server
    participant D as DNS
    S->>R: MAIL FROM: user@example.com
    R->>D: TXT record for example.com?
    D->>R: v=spf1 ip4:203.0.113.10 -all
    R->>R: Is 198.51.100.7 in the list? No
    R->>R: SPF = fail
```

> [!IMPORTANT]
> الـ SPF بيفحص الدومين اللي في الـ **Envelope Sender** (`MAIL FROM`)، **مش** الـ Header From اللي المستخدم بيشوفه. يعني SPF لوحده ممكن يعدّي إيميل مزوّر، لو المهاجم حط دومينه هو في الـ Envelope. وكمان الـ SPF بيفشل كتير لما الإيميل يتعمله **Forward**، لأن الـ Server اللي عمل Forward مش في القايمة.

## DKIM: Was It Signed and Unchanged

الـ **DKIM (DomainKeys Identified Mail)** بيستخدم نفس فكرة الـ **Digital Signature** اللي اتشرحت في الـ Cryptography:

1. الـ Mail Server بتاع المرسل عنده **Private Key**، بيعمل بيه توقيع على أجزاء من الإيميل (الـ Headers المهمة والـ Body).
2. التوقيع بيتحط في Header اسمه `DKIM-Signature`.
3. الـ **Public Key** منشور في الـ DNS.
4. الـ Server المستقبل بيجيب الـ Public Key ويتأكد من التوقيع.

### شكل الـ DKIM-Signature Header

```text
DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=selector1;
    h=from:to:subject:date; bh=2jUSOH9NhtVGCQWNr9BrIAPreKQjO6Sn7XIkfJVOzv8=;
    b=AuUoFEfDxTDkHlLXSZEpZj79LICEps6eda7W3deTVFOk4yAUoqOB...
```

| Tag | المعنى |
|---|---|
| `d=example.com` | الدومين اللي عمل التوقيع |
| `s=selector1` | اسم المفتاح، عشان الدومين ممكن يكون عنده أكتر من مفتاح |
| `h=from:to:subject:date` | الـ Headers اللي دخلت في التوقيع |
| `bh=` | الـ Hash بتاع الـ Body |
| `b=` | التوقيع نفسه |

الـ Public Key بيتجاب من الـ DNS على العنوان ده:

```text
selector1._domainkey.example.com.  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A..."
```

| DKIM بيثبت | DKIM مش بيثبت |
|---|---|
| إن الدومين اللي في `d=` هو اللي وقّع فعلًا | إن الدومين ده هو نفسه اللي في الـ Header From |
| إن الأجزاء الموقّعة ما اتغيرتش في السكة (**Integrity**) | إن الإيميل آمن أو مش Phishing |

> [!TIP]
> ميزة DKIM على SPF إنه بيعيش مع الـ **Forwarding**، لأن التوقيع مربوط بالإيميل نفسه مش بالـ IP اللي بعته، طالما محدش عدّل الأجزاء الموقّعة.

## DMARC: Tying It to the Visible From

المشكلة اللي فاضلة: SPF بيفحص الـ Envelope، وDKIM بيفحص دومين `d=`، ومحدش فيهم بيفحص الـ **Header From** اللي المستخدم بيشوفه. هنا بييجي دور الـ **DMARC (Domain-based Message Authentication, Reporting and Conformance)**.

الـ DMARC بيضيف فكرة اسمها **Alignment**: الإيميل يعدّي الـ DMARC لو **واحد على الأقل** من الاتنين دول حصل:

- **SPF** عدّى، **و**الدومين بتاع الـ Envelope Sender **متطابق** مع دومين الـ Header From.
- **DKIM** عدّى، **و**الدومين اللي في `d=` **متطابق** مع دومين الـ Header From.

### شكل الـ DMARC Record

```text
_dmarc.example.com.  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.com; adkim=r; aspf=r"
```

| Tag | المعنى |
|---|---|
| `p=` | الـ Policy: تعمل إيه في الإيميل اللي فشل |
| `rua=` | ابعت تقارير يومية مجمّعة على الإيميل ده |
| `adkim=r` / `aspf=r` | الـ Alignment **Relaxed**: `mail.example.com` يعتبر متطابق مع `example.com`. لو `s` يبقى **Strict** ولازم يتطابقوا بالظبط |

### الـ Policies التلاتة

| Policy | الإيميل اللي فشل بيحصله إيه |
|---|---|
| `p=none` | يتسلّم عادي، والدومين بياخد تقارير بس (مرحلة مراقبة) |
| `p=quarantine` | يروح الـ Spam / Junk |
| `p=reject` | يترفض خالص وما يوصلش |

> [!IMPORTANT]
> شركات كتير بتبدأ بـ `p=none` عشان تشوف التقارير وتتأكد إن كل خدماتها الشرعية متظبطة، وبعدين تطلع لـ `quarantine` ثم `reject`. دومين عليه `p=none` لسنين معناه إن أي حد يقدر يزوّر الدومين ده والإيميل هيوصل.

## How the Three Work Together

```mermaid
flowchart TD
    M["Incoming email<br/>From: service@bank.com"] --> SPF{"SPF pass<br/>and aligned with bank.com?"}
    M --> DKIM{"DKIM pass<br/>and d= aligned with bank.com?"}
    SPF -->|"Yes"| PASS["DMARC pass: deliver"]
    DKIM -->|"Yes"| PASS
    SPF -->|"No"| CHK{"Did DKIM align?"}
    CHK -->|"No"| POL["DMARC fail: apply bank.com policy<br/>none, quarantine, or reject"]
    CHK -->|"Yes"| PASS
```

| التقنية | السؤال اللي بتجاوبه | الـ DNS Record |
|---|---|---|
| **SPF** | الـ Server ده مسموحله يبعت باسم الدومين؟ | TXT على `example.com` |
| **DKIM** | الإيميل موقّع من الدومين وما اتغيرش؟ | TXT على `selector._domainkey.example.com` |
| **DMARC** | الدومين اللي المستخدم شايفه هو نفسه اللي عدّى الفحص؟ وأعمل إيه لو لأ؟ | TXT على `_dmarc.example.com` |

## Reading the Headers in an Investigation

لما موظف يبلّغ عن إيميل مشبوه، أول حاجة بتعملها إنك تفتح الـ **Full Headers** (في Gmail: Show original، في Outlook: View message source أو Message details) وتدور على `Authentication-Results`:

```text
Authentication-Results: mx.google.com;
       spf=pass (google.com: domain of bounce@mailer-xyz.ru designates 185.220.101.4 as permitted sender) smtp.mailfrom=mailer-xyz.ru;
       dkim=pass header.i=@mailer-xyz.ru;
       dmarc=fail (p=REJECT sp=REJECT dis=NONE) header.from=paypal.com
From: "PayPal" <service@paypal.com>
Return-Path: <bounce@mailer-xyz.ru>
```

| السطر | التفسير |
|---|---|
| `spf=pass ... smtp.mailfrom=mailer-xyz.ru` | الـ SPF عدّى، بس لدومين المهاجم هو، مش PayPal |
| `dkim=pass header.i=@mailer-xyz.ru` | التوقيع سليم، بس برضه موقّع من دومين المهاجم |
| `dmarc=fail ... header.from=paypal.com` | الدومين اللي المستخدم شايفه (`paypal.com`) مش متطابق مع أي دومين عدّى الفحص، يعني **Spoofing** |

> [!WARNING]
> `spf=pass` و`dkim=pass` لوحدهم **مش** معناهم إن الإيميل سليم. لازم تبص **الدومين اللي عدّى**، وتقارنه بالـ Header From. الحكم النهائي بيجي من الـ **DMARC**.

### تفحص الـ Records بنفسك

```bash
nslookup -type=txt example.com
nslookup -type=txt _dmarc.example.com
```

أو على Linux:

```bash
dig txt _dmarc.example.com +short
```

`-type=txt` في `nslookup` معناه هات الـ TXT Records بس، و`+short` في `dig` بيعرض النتيجة من غير التفاصيل الزيادة.

## What These Controls Do Not Stop

| الهجوم | ليه بيعدّي |
|---|---|
| **Lookalike Domain** (`paypa1.com`، `micros0ft-support.com`) | المهاجم بيمتلك الدومين ده فعلًا، فبيظبط عليه SPF وDKIM وDMARC وكلهم بيعدّوا |
| **Display Name Spoofing** (`"PayPal Support" <random123@gmail.com>`) | الإيميل جاي فعلًا من Gmail وعدّى كل الفحوصات، والمستخدم بيبص على الاسم بس |
| **Compromised Account** | المهاجم سرق حساب حقيقي، فالإيميل جاي من الدومين الصح بالظبط |
| **دومين من غير DMARC أو عليه `p=none`** | مفيش Policy تقول للمستقبل يرفض |

> [!IMPORTANT]
> الـ SPF والـ DKIM والـ DMARC بيحموا **دومينك إنت** من إن حد يزوّره. لكن مش بيحموا موظفينك من إيميل جاي من دومين شبه دومين البنك. عشان كده لازم يكون معاهم **Security Awareness** وفلترة للـ Links والمرفقات، وده اللي اتشرح في الـ Social Engineering & Phishing.

## Career Connection

- في مجال **SOC**، تحليل الـ Email Headers وقراءة نتيجة SPF/DKIM/DMARC هو أول خطوة في أي **Phishing Triage**، وهتعمله يوميًا تقريبًا.
- في مجال **Email Security Engineering**، ظبط الـ Records دي صح لكل خدمات الشركة (الـ Marketing، الـ HR، الـ Ticketing) ونقل الـ DMARC من `none` لـ `reject` مشروع حقيقي بياخد شهور.
- في مجال **Threat Intelligence**، تتبّع الـ Lookalike Domains اللي اتسجلت قريب شبه دومين الشركة بيكشف حملات Phishing قبل ما تبدأ.
- في مجال **GRC**، وجود DMARC بـ `p=reject` بقى متطلب في سياسات كتير، وجوجل وياهو بقوا بيطلبوا DMARC من أي حد بيبعت كميات كبيرة من الإيميلات.

## Key Terms Glossary

| Term | Definition |
|---|---|
| **Envelope Sender (MAIL FROM / Return-Path)** | عنوان المرسل اللي الـ Mail Servers بتستخدمه في التوصيل والـ Bounce. |
| **Header From** | عنوان المرسل اللي بيظهر للمستخدم. |
| **SPF** | TXT Record بيحدد الـ Servers المسموحلها تبعت باسم الدومين. |
| **DKIM** | توقيع رقمي على الإيميل بيثبت الدومين اللي وقّع وإن الأجزاء الموقّعة ما اتغيرتش. |
| **Selector** | اسم بيحدد أنهي DKIM Key يتجاب من الـ DNS. |
| **DMARC** | Policy بتربط SPF وDKIM بالـ Header From وبتحدد يتعمل إيه في الإيميل اللي فشل. |
| **Alignment** | تطابق الدومين اللي عدّى SPF أو DKIM مع دومين الـ Header From. |
| **Authentication-Results** | Header بيضيفه الـ Server المستقبل وفيه نتيجة الفحوصات. |
| **Lookalike Domain** | دومين شبه دومين حقيقي بيستخدمه المهاجم في الـ Phishing. |

## Summary

- الـ **SMTP** مافيهوش أي فحص لهوية المرسل، وعشان كده الـ **Email Spoofing** سهل.
- كل إيميل فيه **Envelope Sender** (للـ Servers) و**Header From** (اللي المستخدم بيشوفه)، وممكن يختلفوا.
- الـ **SPF** بيحدد الـ Servers المسموحلها تبعت باسم الدومين، وبيفحص الـ Envelope Sender مش الـ Header From، وبيفشل مع الـ Forwarding.
- الـ **DKIM** توقيع رقمي بيثبت إن الدومين اللي في `d=` وقّع الإيميل وإنه ما اتغيرش، والـ Public Key بيتجاب من `selector._domainkey`.
- الـ **DMARC** بيشترط **Alignment** بين الدومين اللي عدّى SPF أو DKIM والـ Header From، وبيحدد Policy: **none** أو **quarantine** أو **reject**.
- في تحقيق الـ Phishing، اقرا الـ **Authentication-Results**، وما تكتفيش بـ `spf=pass`: الحكم الحقيقي من الـ DMARC ومقارنة الدومينات.
- التقنيات دي مش بتوقف الـ **Lookalike Domains** ولا الـ **Display Name Spoofing** ولا الحسابات المسروقة، وعشان كده الـ Awareness والفلترة لازم يكونوا معاها.
