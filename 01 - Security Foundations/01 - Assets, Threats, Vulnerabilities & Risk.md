| Topic | Level | Reading Time | Prerequisites |
|---|---|---|---|
| Assets, Threats, Vulnerabilities, and Risk | Beginner | ~18 min | None |

> **الهدف من الـ Section ده:**  
> هتتعلم المصطلحات اللي كل حاجة في الأمن السيبراني مبنية عليها: الـ Asset، الـ Vulnerability، الـ Threat، الـ Exploit، والـ Risk، وإزاي بيرتبطوا ببعض. وهتعرف مين الـ Threat Actors، وأنواع الـ Security Controls، والطرق الأربعة اللي المؤسسة بتتعامل بيها مع أي Risk. المصطلحات دي هتقابلك في كل نوتة جاية، فلازم تبقى واضحة جدًا من الأول.

## Learning Objectives

By the end of this section, you will be able to:

- Define **asset**, **vulnerability**, **threat**, **exploit**, and **risk**, and explain how they connect.
- Calculate risk in simple terms as **likelihood × impact**.
- Name the main types of **threat actors** and what motivates each one.
- Explain **attack surface** and **attack vector** with examples.
- Classify **security controls** by function (preventive, detective, corrective) and by type (administrative, technical, physical).
- Describe the four ways an organization treats a risk: **mitigate, transfer, accept, avoid**.

## Table of Contents

- [Why Start With Vocabulary](#why-start-with-vocabulary)
- [Asset: What You Protect](#asset-what-you-protect)
- [Vulnerability: The Weakness](#vulnerability-the-weakness)
- [Threat and Threat Actor: Who Could Cause Harm](#threat-and-threat-actor-who-could-cause-harm)
- [Exploit: Turning a Weakness Into an Attack](#exploit-turning-a-weakness-into-an-attack)
- [Risk: Putting It All Together](#risk-putting-it-all-together)
- [Attack Surface and Attack Vector](#attack-surface-and-attack-vector)
- [Security Controls](#security-controls)
- [Treating Risk: Four Options](#treating-risk-four-options)
- [A Complete Example](#a-complete-example)
- [Career Connection](#career-connection)
- [Key Terms Glossary](#key-terms-glossary)
- [Summary](#summary)

## Why Start With Vocabulary

لما تقرا Alert أو تقرير أمني، هتلاقي جمل زي: "الـ **Vulnerability** دي على **Asset** حساس، وفيه **Exploit** منشور، فالـ **Risk** عالي". لو الكلمات دي مش واضحة، الجملة كلها هتبقى غامضة.

> [!NOTE]
> فكّر في بيتك: **البيت والحاجات اللي فيه** هما الـ Asset، و**الشباك اللي قفله بايظ** هو الـ Vulnerability، و**الحرامي اللي في المنطقة** هو الـ Threat، و**الطريقة اللي الحرامي يفتح بيها الشباك** هي الـ Exploit، و**احتمال إنه يسرقك فعلًا وقيمة اللي هيسرقه** هما الـ Risk.

## Asset: What You Protect

الـ **Asset** هو أي حاجة ليها قيمة للمؤسسة، ولو اتأذت المؤسسة هتخسر.

| نوع الـ Asset | أمثلة |
|---|---|
| **Hardware** | Servers، Laptops، Routers، Firewalls |
| **Software** | الـ Applications، نظام التشغيل، الـ Databases |
| **Data** | بيانات العملاء، المرتبات، الـ Source Code، الأسرار التجارية |
| **People** | الموظفين وخبراتهم وحساباتهم |
| **Reputation** | ثقة العملاء في اسم الشركة |

> [!IMPORTANT]
> مش كل الـ Assets بنفس القيمة. Server فيه بيانات بطاقات العملاء أهم بكتير من طابعة في الدور التالت. الفرق ده هو اللي بيحدد إنت هتحمي إيه الأول.

## Vulnerability: The Weakness

الـ **Vulnerability** هي نقطة ضعف في Asset ممكن حد يستغلها عشان يأذيه.

| مصدر الـ Vulnerability | مثال |
|---|---|
| **Software Bug** | برنامج مش بيتأكد من طول الـ Input، فيحصل Buffer Overflow |
| **Misconfiguration** | Database متاحة على الإنترنت من غير Password |
| **Missing Patch** | Server ما اتعملوش Update بقاله سنة |
| **Weak Credentials** | Password زي `123456` أو Default Password ما اتغيرش |
| **Human** | موظف بيدوس على أي Link في أي إيميل |

الـ Vulnerabilities المعروفة بتاخد رقم عالمي اسمه **CVE** (زي `CVE-2021-44228`)، وده هتشوفه بالتفصيل في الـ Vulnerability Scanning.

> [!NOTE]
> الـ **Zero-Day** هي Vulnerability محدش يعرف عنها لسه غير المهاجم، فمفيش ليها Patch. عشان كده خطيرة جدًا.

## Threat and Threat Actor: Who Could Cause Harm

الـ **Threat** هو أي حاجة ممكن تستغل Vulnerability وتسبب ضرر. ممكن يكون إنسان (مهاجم)، أو حدث طبيعي (حريقة أو فيضان)، أو حتى غلطة غير مقصودة من موظف.

الـ **Threat Actor** هو الشخص أو المجموعة اللي ورا الهجوم:

| Threat Actor | الدافع | المهارة | مثال |
|---|---|---|---|
| **Cybercriminals** | فلوس | متوسطة لعالية | عصابات الـ Ransomware |
| **Nation-State / APT** | تجسس، تخريب لصالح دولة | عالية جدًا | مجموعات بتستهدف بنية تحتية لدول تانية |
| **Hacktivists** | قضية سياسية أو اجتماعية | متفاوتة | تشويه مواقع حكومية (Defacement) أو DDoS |
| **Insiders** | انتقام، فلوس، أو غلطة | عندهم وصول جاهز | موظف بيسرّب بيانات قبل ما يسيب الشركة |
| **Script Kiddies** | فضول أو شهرة | قليلة، بيستخدموا أدوات جاهزة | تشغيل أداة Scan جاهزة على أي IP |

> [!TIP]
> الـ **APT (Advanced Persistent Threat)** اسمها كده لأنها **Advanced** (مهارات وأدوات متقدمة)، و**Persistent** (بتفضل جوه الشبكة شهور من غير ما حد يحس)، و**Threat** (هدفها واضح ومموّلة كويس).

> [!WARNING]
> الـ **Insider Threat** من أصعب الأنواع في الاكتشاف، لأن الشخص عنده صلاحيات شرعية أصلًا. مش كل Insider شرير، كتير من الحوادث بتحصل بالغلط، زي موظف بعت ملف حساس لإيميل غلط.

## Exploit: Turning a Weakness Into an Attack

الـ **Exploit** هو الكود أو الطريقة اللي بتستغل Vulnerability معينة عشان تعمل حاجة مش مفروض تحصل: تشغيل أوامر، سرقة بيانات، أو وقف الخدمة.

```mermaid
flowchart LR
    TA["Threat Actor"] -->|"uses"| EX["Exploit"]
    EX -->|"targets"| V["Vulnerability"]
    V -->|"exists in"| A["Asset"]
    A -->|"compromise causes"| I["Impact"]
```

> [!IMPORTANT]
> وجود Vulnerability لوحده مش معناه إن فيه هجوم. الخطر بيزيد جدًا لما يبقى فيه **Exploit منشور** وسهل الاستخدام، لأن ساعتها أي حد (حتى Script Kiddie) يقدر يستغلها.

## Risk: Putting It All Together

الـ **Risk** هو احتمال إن Threat يستغل Vulnerability ويأذي Asset، مضروب في حجم الضرر لو ده حصل.

```text
Risk = Likelihood × Impact
```

| | Impact قليل | Impact عالي |
|---|---|---|
| **Likelihood عالي** | Medium | **Critical** |
| **Likelihood قليل** | Low | Medium |

أمثلة:

| السيناريو | Likelihood | Impact | Risk |
|---|---|---|---|
| Server عليه بيانات العملاء، مكشوف على الإنترنت، ومش متحدث، والـ Exploit بتاعه منشور | عالي | عالي | **Critical** |
| طابعة داخلية فيها ثغرة، ومش متاحة من الإنترنت | قليل | قليل | Low |
| Laptop المدير المالي من غير Disk Encryption وبيسافر كتير | متوسط | عالي | High |

> [!NOTE]
> لو مفيش Vulnerability، أو مفيش Threat، أو الـ Asset مالوش قيمة، الـ Risk بيقرب من الصفر. الثلاثة لازم يكونوا موجودين مع بعض عشان يبقى فيه Risk حقيقي.

## Attack Surface and Attack Vector

- الـ **Attack Surface** هو **مجموع** كل النقط اللي المهاجم ممكن يدخل منها: كل Port مفتوح، كل Application على الإنترنت، كل حساب موظف، كل جهاز.
- الـ **Attack Vector** هو **الطريق المحدد** اللي المهاجم استخدمه فعلًا عشان يدخل.

| Attack Vector | مثال |
|---|---|
| **Email** | إيميل Phishing فيه مرفق خبيث |
| **Web Application** | SQL Injection في فورم Login |
| **Remote Services** | RDP مفتوح على الإنترنت بـ Password ضعيف |
| **Removable Media** | USB فيه Malware |
| **Supply Chain** | Update ملوّث لبرنامج الشركة بتستخدمه |

> [!TIP]
> كل برنامج زيادة، وكل Port مفتوح من غير لازمة، وكل حساب قديم ما اتقفلش، بيكبّر الـ Attack Surface. عشان كده الـ **Hardening** هدفه الأساسي إنه **يصغّر** الـ Attack Surface.

## Security Controls

الـ **Security Control** هو أي إجراء بيقلل الـ Risk. بيتقسم بطريقتين:

### حسب الوظيفة (Function)

| Function | بيعمل إيه | أمثلة |
|---|---|---|
| **Preventive** | يمنع الهجوم قبل ما يحصل | Firewall، MFA، Patching |
| **Detective** | يكتشف الهجوم وهو بيحصل أو بعده | IDS، SIEM، مراجعة الـ Logs |
| **Corrective** | يصلّح الضرر ويرجّع الوضع | Backups، Incident Response، إعادة تثبيت النظام |

### حسب النوع (Type)

| Type | أمثلة |
|---|---|
| **Administrative** | السياسات، التدريب، إجراءات التعيين والفصل |
| **Technical** | Firewalls، Encryption، Antivirus، Access Control |
| **Physical** | أقفال، كاميرات، كروت دخول، حراسة |

```mermaid
flowchart LR
    P["Preventive<br/>Stop it"] --> D["Detective<br/>Spot it"]
    D --> C["Corrective<br/>Recover from it"]
```

> [!IMPORTANT]
> مفيش Control واحد كفاية. المؤسسة الناضجة بتجمع Preventive وDetective وCorrective مع بعض، لأن الـ Preventive هيفشل في يوم من الأيام، ولازم يكون فيه حد يكتشف ويصلّح. وده بالظبط شغل الـ SOC: الجزء الـ **Detective**.

## Treating Risk: Four Options

بعد ما المؤسسة تحسب الـ Risk، عندها 4 اختيارات:

| الاختيار | المعنى | مثال |
|---|---|---|
| **Mitigate (تقليل)** | تحط Controls تقلل الـ Likelihood أو الـ Impact | تعمل Patch وتحط MFA |
| **Transfer (نقل)** | تنقل الخسارة المالية لطرف تاني | Cyber Insurance، أو استضافة عند Cloud Provider |
| **Accept (قبول)** | تقبل الـ Risk لأن تكلفة الحل أكبر من الخسارة المتوقعة | طابعة قديمة في غرفة مقفولة |
| **Avoid (تجنب)** | توقف النشاط اللي جايب الـ Risk خالص | تقفل خدمة قديمة مش محتاجينها |

> [!WARNING]
> قرار الـ **Accept** بيتاخد من الإدارة، مش من الـ Analyst، ولازم يكون مكتوب. الـ Risk اللي محدش اتكلم عنه مش "مقبول"، ده ببساطة **مش متشاف**.

## A Complete Example

```mermaid
flowchart TB
    A["Asset: Web server with customer database"] --> V["Vulnerability: Outdated software with a public CVE"]
    V --> T["Threat Actor: Ransomware gang scanning the internet"]
    T --> E["Exploit: Public exploit code for that CVE"]
    E --> R["Risk: High likelihood x high impact = Critical"]
    R --> M["Treatment: Mitigate by patching now, plus WAF and monitoring"]
```

1. **Asset:** Web Server عليه Database العملاء.
2. **Vulnerability:** نسخة قديمة من برنامج الـ Web Server فيها CVE معروف.
3. **Threat Actor:** عصابة Ransomware بتعمل Scan على الإنترنت كله بتدور على الـ CVE ده.
4. **Exploit:** كود جاهز ومنشور.
5. **Risk:** Critical، لأن الاحتمال عالي والضرر ضخم.
6. **Treatment:** Mitigate فورًا بالـ Patch، ومعاه Detective Control (Monitoring) لو حد سبق ودخل.

## Career Connection

المصطلحات دي هي اللغة المشتركة في كل مسارات المجال:

- في مجال **SOC**، بتستخدمها عشان تحدد أولوية الـ Alert: Alert على Asset حساس فيه Vulnerability معروفة أهم من Alert على جهاز Test.
- في مجال **Vulnerability Management**، الشغل كله هو تقييم الـ Vulnerabilities وحساب الـ Risk وترتيب الـ Patching.
- في مجال **GRC**، الـ Risk Assessment وقرارات الـ Mitigate/Transfer/Accept/Avoid هي جوهر الشغل اليومي.
- في مجال **Threat Intelligence**، فهم الـ Threat Actors ودوافعهم بيساعد المؤسسة تعرف مين ممكن يستهدفها.

## Key Terms Glossary

| Term | Definition |
|---|---|
| **Asset** | أي حاجة ليها قيمة للمؤسسة: أجهزة، برامج، بيانات، ناس، سمعة. |
| **Vulnerability** | نقطة ضعف في Asset ممكن تتستغل. |
| **Threat** | أي حاجة ممكن تستغل Vulnerability وتسبب ضرر. |
| **Threat Actor** | الشخص أو المجموعة اللي ورا الهجوم. |
| **Exploit** | الكود أو الطريقة اللي بتستغل Vulnerability معينة. |
| **Risk** | احتمال حدوث الضرر مضروب في حجمه (Likelihood × Impact). |
| **Zero-Day** | Vulnerability مش معروفة للمصنّع ومفيش ليها Patch. |
| **APT** | مهاجم متقدم ومموّل بيفضل جوه الشبكة فترة طويلة. |
| **Attack Surface** | كل النقط الممكنة اللي المهاجم يقدر يدخل منها. |
| **Attack Vector** | الطريق المحدد اللي المهاجم استخدمه فعلًا. |
| **Security Control** | أي إجراء بيقلل الـ Risk. |

## Summary

- الـ **Asset** هو اللي بتحميه، والـ **Vulnerability** هي نقطة الضعف فيه، والـ **Threat** هو اللي ممكن يستغلها، والـ **Exploit** هو طريقة الاستغلال.
- الـ **Risk = Likelihood × Impact**، ولو أي عنصر من الـ Asset أو الـ Vulnerability أو الـ Threat مش موجود، الـ Risk بيقل جدًا.
- الـ **Threat Actors** أنواع: Cybercriminals وNation-State/APT وHacktivists وInsiders وScript Kiddies، وكل نوع ليه دافع ومستوى مهارة مختلف.
- الـ **Attack Surface** هو كل نقط الدخول الممكنة، والـ **Attack Vector** هو الطريق اللي اتستخدم فعلًا، والـ Hardening هدفه تصغير الـ Attack Surface.
- الـ **Security Controls** بتتقسم حسب الوظيفة (**Preventive، Detective، Corrective**) وحسب النوع (**Administrative، Technical، Physical**).
- المؤسسة بتتعامل مع الـ Risk بـ 4 طرق: **Mitigate، Transfer، Accept، Avoid**، وقرار الـ Accept لازم يكون من الإدارة ومكتوب.
