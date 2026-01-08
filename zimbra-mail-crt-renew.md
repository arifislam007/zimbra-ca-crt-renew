# Zimbra SSL Certificate Renewal

## Command History Analysis & Corrected Procedure

**Domain:** mail.cdssssl.com
**Organization:** CDSL
**Location:** Dhaka, BD
**Certificate Type:** Commercial SSL

---

## 1. Background

This document is prepared by analyzing the historical Zimbra SSL-related commands executed on the server. The goal is to:

* Understand what was done previously
* Identify mistakes and inconsistencies
* Provide a clean, correct, and repeatable SSL renewal procedure for future use

---

## 2. Timeline & Analysis of Historical Commands

### 2.1 CSR Creation (Correct)

```bash
zmcertmgr createcsr comm -new -subject "/C=BD/ST=Dhaka/L=Dhaka/O=CDSL/OU=IT/CN=mail.cdssssl.com"
```

✔ Correctly generated CSR using Zimbra commercial certificate workflow.

CSR was verified:

```bash
cat /opt/zimbra/ssl/zimbra/commercial/commercial.csr
```

---

### 2.2 Initial Certificate Deployment Attempts (Incorrect)

```bash
zmcertmgr verifycrt comm /opt/zimbra/ssl/zimbra/commercial/commercial.key /opt/ssl/mail_cdssssl_com.crt
zmcertmgr deploycrt comm /opt/zimbra/ssl/zimbra/commercial/commercial.key /opt/ssl/mail_cdssssl_com.crt
```

❌ **Problem:** CA bundle was missing. Commercial SSL certificates require the intermediate chain.

Multiple repeated attempts were made with incomplete arguments:

```bash
zmcertmgr verifycrt comm /opt/ssl/mail_cdssssl_com.crt
zmcertmgr deploycrt comm /opt/ssl/mail_cdssssl_com.crt
```

❌ Invalid syntax for commercial certificates.

---

### 2.3 Correct Verification with CA Bundle (Correct)

```bash
zmcertmgr verifycrt comm \
/opt/zimbra/ssl/zimbra/commercial/commercial.key \
/opt/ssl/mail_cdssssl_com.crt \
/opt/ssl/mail_cdssssl_com.ca-bundle
```

✔ This is the **correct verification command**.

---

### 2.4 Final Correct Deployment (Correct)

```bash
zmcertmgr deploycrt comm \
/opt/ssl/mail_cdssssl_com.crt \
/opt/ssl/mail_cdssssl_com.ca-bundle
```

✔ Proper deployment syntax used.

Restart applied:

```bash
zmcontrol restart
```

---

## 3. Identified Issues

| Issue                                 | Impact                   |
| ------------------------------------- | ------------------------ |
| Missing CA bundle in early attempts   | PKIX validation failures |
| Incorrect deploycrt syntax            | Deployment confusion     |
| Multiple retries without verification | SSL inconsistency        |

These issues likely caused the later **PKIX path validation failed** errors in Zimbra CLI tools.

---

## 4. Correct & Recommended SSL Renewal Procedure (Clean Version)

### Step 1: Switch to Zimbra User

```bash
su - zimbra
```

---

### Step 2: Verify Certificate & Key Match

```bash
openssl x509 -noout -modulus -in /opt/ssl/newcert/mail_cdssssl_com.crt | openssl md5
openssl rsa  -noout -modulus -in /opt/zimbra/ssl/zimbra/commercial/commercial.key | openssl md5
```

✔ Hash values **must match**

---

### Step 3: Verify Certificate Chain

```bash
zmcertmgr verifycrt comm \
/opt/zimbra/ssl/zimbra/commercial/commercial.key \
/opt/ssl/newcert/mail_cdssssl_com.crt \
/opt/ssl/newcert/mail_cdssssl_com.ca-bundle
```

Expected result:

```
Verification successful
```

---

### Step 4: Deploy Certificate

```bash
zmcertmgr deploycrt comm \
/opt/ssl/newcert/mail_cdssssl_com.crt \
/opt/ssl/newcert/mail_cdssssl_com.ca-bundle
```

---

### Step 5: Restart Zimbra Services

```bash
zmcontrol restart
```

---

### Step 6: Confirm Deployment

```bash
zmcertmgr viewdeployedcrt
```

Verify:

* Correct domain
* New expiry date
* No warnings

---

## 5. Best Practices & Notes

* Always include **CA bundle** for commercial SSL
* Never pass the private key during `deploycrt`
* Always run `verifycrt` before deployment
* Keep backup of `/opt/zimbra/ssl/zimbra/commercial/`
* Renew certificates **before expiry** to avoid PKIX errors

---

## 6. Conclusion

The SSL certificate was ultimately deployed correctly, but earlier incorrect commands caused confusion and potential trust issues. Following the **clean procedure above** will ensure stable SSL operation and prevent Java PKIX validation errors in Zimbra.

---

**Document prepared for operational reference and audit purposes.**
