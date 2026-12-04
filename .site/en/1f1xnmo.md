| Topic | Level | Reading Time | Prerequisites |
|---|---|---|---|
| Email Security: SPF, DKIM, and DMARC | Intermediate | ~22 min | How Email Works, basic idea of DNS records and digital signatures |

> **Goal of this section:**  
> You'll understand why email is easy to forge in the first place, and how the three techniques **SPF**, **DKIM**, and **DMARC** work together to prove an email really comes from the domain it claims. You'll learn to read the **email headers** and pull the result of these checks out of them, which is the first thing you do when analyzing any phishing email.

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

**SMTP** was designed in the 1980s for a small network where people knew each other, so it had no check on the sender's identity at all. Any mail server can send an email and put any address in the sender field, even `ceo@yourcompany.com`.

That's exactly what makes **email spoofing** easy, and what makes phishing attackers' most successful way in.

> [!NOTE]
> Think of email like a letter in the post: anyone can write "From: National Bank" on the back of the envelope. The post office doesn't check. The techniques we'll explain are additions that let the bank tell the world "letters from me only leave from this post office, and they're stamped with this seal".

## Two "From" Addresses

Every email has two sender addresses, and this is very important for understanding the checks:

| | Envelope Sender | Header From |
|---|---|---|
| **Also called** | `MAIL FROM` or `Return-Path` | `From:` |
| **Who sees it** | Mail servers only | **The user**; it's what appears in Outlook or Gmail |
| **Used for** | Delivering bounce messages if the email fails | Display |
| **Can they differ?** | Yes, and it happens normally with newsletter services | |

```text
Return-Path: <bounce-7731@mailer.example-sender.net>    <- Envelope sender
From: "PayPal Support" <service@paypal.com>             <- What the user sees
```

> [!WARNING]
> An attacker can make the envelope sender their own domain (to pass certain checks) and write the bank's domain in the header From. The user only sees the header From.

## SPF: Who Is Allowed to Send

**SPF (Sender Policy Framework)** is a **TXT record** in the domain's DNS that says: "This is the list of servers allowed to send email in my name".

### What an SPF Record Looks Like

```text
example.com.  TXT  "v=spf1 ip4:203.0.113.10 include:_spf.google.com -all"
```

| Part | Meaning |
|---|---|
| `v=spf1` | This is an SPF record, version 1 |
| `ip4:203.0.113.10` | This IP is allowed to send |
| `include:_spf.google.com` | Plus any server listed in Google's SPF (if the company uses Google Workspace) |
| `-all` | Any other server: **fail** (reject) |

### The Qualifier at the End

| Qualifier | Meaning | Assessment |
|---|---|---|
| `-all` | Fail: anyone not on the list isn't allowed | The strongest |
| `~all` | SoftFail: not allowed, but accept the email and mark it | Common |
| `?all` | Neutral: no opinion | Weak |
| `+all` | Anyone is allowed | **A serious mistake**, as if there were no SPF |

### How the Check Happens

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
> SPF checks the domain in the **envelope sender** (`MAIL FROM`), **not** the header From the user sees. So SPF on its own can pass a forged email if the attacker puts their own domain in the envelope. SPF also often fails when an email is **forwarded**, because the forwarding server isn't on the list.

## DKIM: Was It Signed and Unchanged

**DKIM (DomainKeys Identified Mail)** uses the same idea as the **digital signature** explained in Cryptography:

1. The sender's mail server has a **private key** it uses to sign parts of the email (the important headers and the body).
2. The signature is placed in a header called `DKIM-Signature`.
3. The **public key** is published in DNS.
4. The receiving server fetches the public key and verifies the signature.

### What the DKIM-Signature Header Looks Like

```text
DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=selector1;
    h=from:to:subject:date; bh=2jUSOH9NhtVGCQWNr9BrIAPreKQjO6Sn7XIkfJVOzv8=;
    b=AuUoFEfDxTDkHlLXSZEpZj79LICEps6eda7W3deTVFOk4yAUoqOB...
```

| Tag | Meaning |
|---|---|
| `d=example.com` | The domain that made the signature |
| `s=selector1` | The key's name, because a domain can have more than one key |
| `h=from:to:subject:date` | The headers included in the signature |
| `bh=` | The hash of the body |
| `b=` | The signature itself |

The public key is fetched from DNS at this address:

```text
selector1._domainkey.example.com.  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A..."
```

| DKIM Proves | DKIM Does Not Prove |
|---|---|
| That the domain in `d=` really made the signature | That this domain is the same one in the header From |
| That the signed parts weren't changed on the way (**integrity**) | That the email is safe or not phishing |

> [!TIP]
> DKIM's advantage over SPF is that it survives **forwarding**, because the signature is tied to the email itself, not to the IP that sent it, as long as nobody changes the signed parts.

## DMARC: Tying It to the Visible From

The remaining problem: SPF checks the envelope, DKIM checks the `d=` domain, and neither checks the **header From** the user sees. This is where **DMARC (Domain-based Message Authentication, Reporting and Conformance)** comes in.

DMARC adds an idea called **alignment**: the email passes DMARC if **at least one** of these two things happens:

- **SPF** passes, **and** the envelope sender's domain **matches** the header From domain.
- **DKIM** passes, **and** the domain in `d=` **matches** the header From domain.

### What a DMARC Record Looks Like

```text
_dmarc.example.com.  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.com; adkim=r; aspf=r"
```

| Tag | Meaning |
|---|---|
| `p=` | The policy: what to do with an email that fails |
| `rua=` | Send daily aggregate reports to this address |
| `adkim=r` / `aspf=r` | **Relaxed** alignment: `mail.example.com` counts as matching `example.com`. With `s` it's **strict** and they must match exactly |

### The Three Policies

| Policy | What Happens to an Email That Fails |
|---|---|
| `p=none` | Delivered as normal, and the domain only gets reports (a monitoring phase) |
| `p=quarantine` | Goes to spam / junk |
| `p=reject` | Rejected outright and never delivered |

> [!IMPORTANT]
> Many companies start with `p=none` to read the reports and make sure all their legitimate services are set up, then move to `quarantine` and then `reject`. A domain left on `p=none` for years means anyone can forge that domain and the email will arrive.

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

| Technique | The Question It Answers | DNS Record |
|---|---|---|
| **SPF** | Is this server allowed to send in the domain's name? | TXT on `example.com` |
| **DKIM** | Was the email signed by the domain and left unchanged? | TXT on `selector._domainkey.example.com` |
| **DMARC** | Is the domain the user sees the same one that passed the checks? And what do I do if not? | TXT on `_dmarc.example.com` |

## Reading the Headers in an Investigation

When an employee reports a suspicious email, the first thing you do is open the **full headers** (in Gmail: Show original; in Outlook: View message source or Message details) and look for `Authentication-Results`:

```text
Authentication-Results: mx.google.com;
       spf=pass (google.com: domain of bounce@mailer-xyz.ru designates 185.220.101.4 as permitted sender) smtp.mailfrom=mailer-xyz.ru;
       dkim=pass header.i=@mailer-xyz.ru;
       dmarc=fail (p=REJECT sp=REJECT dis=NONE) header.from=paypal.com
From: "PayPal" <service@paypal.com>
Return-Path: <bounce@mailer-xyz.ru>
```

| Line | Interpretation |
|---|---|
| `spf=pass ... smtp.mailfrom=mailer-xyz.ru` | SPF passed, but for the attacker's own domain, not PayPal's |
| `dkim=pass header.i=@mailer-xyz.ru` | The signature is valid, but it was also signed by the attacker's domain |
| `dmarc=fail ... header.from=paypal.com` | The domain the user sees (`paypal.com`) doesn't match any domain that passed the checks, meaning **spoofing** |

> [!WARNING]
> `spf=pass` and `dkim=pass` on their own do **not** mean the email is legitimate. You have to look at **which domain passed** and compare it with the header From. The final verdict comes from **DMARC**.

### Check the Records Yourself

```bash
nslookup -type=txt example.com
nslookup -type=txt _dmarc.example.com
```

Or on Linux:

```bash
dig txt _dmarc.example.com +short
```

`-type=txt` in `nslookup` means return only TXT records, and `+short` in `dig` shows the result without the extra details.

## What These Controls Do Not Stop

| Attack | Why It Gets Through |
|---|---|
| **Lookalike domain** (`paypa1.com`, `micros0ft-support.com`) | The attacker actually owns that domain, so they set up SPF, DKIM, and DMARC on it, and all of them pass |
| **Display name spoofing** (`"PayPal Support" <random123@gmail.com>`) | The email really does come from Gmail and passes every check, and the user only looks at the name |
| **Compromised account** | The attacker stole a real account, so the email comes from exactly the right domain |
| **A domain with no DMARC, or with `p=none`** | There's no policy telling the receiver to reject |

> [!IMPORTANT]
> SPF, DKIM, and DMARC protect **your own domain** from being forged. They don't protect your employees from an email sent from a domain that looks like the bank's. That's why they must be paired with **security awareness** and filtering of links and attachments, as explained in Social Engineering & Phishing.

## Career Connection

- In the **SOC**, analyzing email headers and reading the SPF/DKIM/DMARC results is the first step of any **phishing triage**, and you'll do it almost every day.
- In **Email Security Engineering**, setting these records up correctly for every company service (marketing, HR, ticketing) and moving DMARC from `none` to `reject` is a real project that takes months.
- In **Threat Intelligence**, tracking recently registered lookalike domains that resemble the company's domain exposes phishing campaigns before they start.
- In **GRC**, having DMARC at `p=reject` has become a requirement in many policies, and Google and Yahoo now require DMARC from anyone sending large volumes of email.

## Key Terms Glossary

| Term | Definition |
|---|---|
| **Envelope Sender (MAIL FROM / Return-Path)** | The sender address mail servers use for delivery and bounces. |
| **Header From** | The sender address shown to the user. |
| **SPF** | A TXT record listing the servers allowed to send in the domain's name. |
| **DKIM** | A digital signature on the email proving which domain signed it and that the signed parts weren't changed. |
| **Selector** | A name that tells the receiver which DKIM key to fetch from DNS. |
| **DMARC** | A policy that ties SPF and DKIM to the header From and decides what happens to an email that fails. |
| **Alignment** | A match between the domain that passed SPF or DKIM and the header From domain. |
| **Authentication-Results** | A header added by the receiving server containing the results of the checks. |
| **Lookalike Domain** | A domain resembling a real one, used by an attacker for phishing. |

## Summary

- **SMTP** has no check on the sender's identity, which is why **email spoofing** is easy.
- Every email has an **envelope sender** (for servers) and a **header From** (what the user sees), and they can differ.
- **SPF** lists the servers allowed to send in the domain's name; it checks the envelope sender, not the header From, and it fails with forwarding.
- **DKIM** is a digital signature proving that the domain in `d=` signed the email and that it wasn't changed, and the public key is fetched from `selector._domainkey`.
- **DMARC** requires **alignment** between the domain that passed SPF or DKIM and the header From, and sets a policy: **none**, **quarantine**, or **reject**.
- In a phishing investigation, read the **Authentication-Results**, and don't stop at `spf=pass`: the real verdict comes from DMARC and comparing the domains.
- These techniques don't stop **lookalike domains**, **display name spoofing**, or stolen accounts, which is why awareness and filtering must go with them.
