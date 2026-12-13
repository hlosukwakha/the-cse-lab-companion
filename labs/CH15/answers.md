# Lab 15 Answer Key & Rubric: SAML 2.0 Cert Rollover, Entra Group Overage, `SameSite` Cookies, and SCIM 2.0

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 15, §15.8, *Federation and provisioning*, page 198.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Coordinate an overlapping metadata/signing key rollover where supported, test both keys with a staging login, monitor signature failures, retain authorised previous metadata for rollback.
2. Check issuer, audience, destination/ACS, InResponseTo, assertion signature, NotBefore/NotOnOrAfter and UTC clock; correlate IdP and SP logs without exposing assertions.
3. Follow the supported group-overage resolution mechanism and least-privilege Graph access; inspect cookie SameSite/Secure, browser policies and ACS POST redirect chain.
4. Contain active access using authorised suspension/session revocation as appropriate; inspect SCIM PATCH operations, active boolean, server response, subsequent GET and audit events. Verify deprovisioning end to end.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 15: Enterprise Federation, SSO, SAML 2.0, SCIM 2.0, and Provisioning

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 SAML/SCIM simulator `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: SAML 2.0 Cert Rollover & Entra `AADSTS` Codes (Artefact 1)

### 1. Three-Step Zero-Downtime Signing-Certificate Rollover

Both **Microsoft Entra ID** and **Okta** (multi-active SAML signing certificates, book reference baseline: December 2026) avoid SSO outages via three steps [[288](../../REFERENCES.md#reference-288), [289](../../REFERENCES.md#reference-289)]:
1. **Stage** the new signing certificate (`THUMB_2026_2029`) in the IdP while keeping `THUMB_2023_2026` active.
2. **Dual-Trust on SP:** Upload `THUMB_2026_2029` to Kestrel's SP trust store *alongside* `THUMB_2023_2026`.
3. **Activate & Retire:** Activate `THUMB_2026_2029` in the IdP, verify logins, then remove the expired certificate from Kestrel [[288](../../REFERENCES.md#reference-288), [289](../../REFERENCES.md#reference-289)].

### 2. Decoding Entra `AADSTS` Codes & SAML 2.0 Core Semantics

- **`AADSTS50011`:** `AssertionConsumerServiceURL` (Reply URL) in the SP's `AuthnRequest` (`https://stage.kestrel-saas.example/sso/saml/acs`) is not registered in Entra ID [[290](../../REFERENCES.md#reference-290)].
- **`AADSTS750054`:** Missing SAML request/response (e.g., direct bookmark to IdP endpoint) [[290](../../REFERENCES.md#reference-290)].
- **`AADSTS50010`:** SP EntityID / Audience URI mismatch [[290](../../REFERENCES.md#reference-290)].
- **`AADSTS500133`:** Assertion timestamp/lifetime failure (`NotBefore`/`NotOnOrAfter` clock skew) [[290](../../REFERENCES.md#reference-290), [282](../../REFERENCES.md#reference-282)].
- **`AADSTS50070` / `AADSTS50071`:** `NameID` format unavailable (`50070`) or sign-in/sign-out session failure (`50071`) [[290](../../REFERENCES.md#reference-290)].
- **OASIS SAML 2.0 semantics:** **SP-initiated** flows send an `<AuthnRequest>` from SP to IdP (via **HTTP-Redirect** or **HTTP-POST** binding); **IdP-initiated** flows send an unsolicited `<Response>` from an IdP app tile; web SSO uses **`HTTP-POST`** to the ACS URL with `cm:bearer` subject confirmation and optional `RelayState` deep-link URL [[282](../../REFERENCES.md#reference-282), [283](../../REFERENCES.md#reference-283), [284](../../REFERENCES.md#reference-284), [285](../../REFERENCES.md#reference-285)]. Match `NameID` on an immutable identifier rather than a mutable email address so name changes do not orphan accounts [[282](../../REFERENCES.md#reference-282)].

---

## Part 2: Worked Solutions: Entra Group Overage, `SameSite` & Keycloak (Artefact 2)

1. **Microsoft Entra ID Group-Claim Ceilings (Dec 2026):** Entra caps emitted group claims at **`150` groups for SAML tokens**, **`200` groups for JWTs**, and **`1,000` groups for filtered/regex group claims** [[291](../../REFERENCES.md#reference-291)]. Because the VP of Finance belongs to `184 > 150` groups, Entra withheld the `groups` attribute and sent `groups.link` instead. **Clean fix:** Configure the Kestrel Entra enterprise app to emit **App Roles** or **Groups assigned to the application** (dropping emitted groups from `184` to ~`3`); do **not** delete AD groups [[291](../../REFERENCES.md#reference-291)].
2. **Cross-site SAML `POST` cookie loop:** When Entra submits `SAMLResponse` via cross-site `HTTP POST` from `login.microsoftonline.com` to `app.kestrel-saas.example/sso/saml/acs`, modern browsers withhold cookies marked `SameSite=Lax`. Set **`SameSite=None; Secure; HttpOnly`** on SP authentication-state cookies participating in cross-site SAML `POST` bindings [[286](../../REFERENCES.md#reference-286), [175](../../REFERENCES.md#reference-175)].
3. **Keycloak brokering & SLO:** Inspect **IdP Mappers / Client Protocol Mappers** (and mapper sync modes) for missing attributes, configure **ACR-to-LoA** mappings for step-up authentication, and verify the SP signs its back-channel logout requests (modern Keycloak upgrades enforce client signatures on back-channel SLO) [[287](../../REFERENCES.md#reference-287)].

---

## Part 3: Worked Solutions: SCIM 2.0 Deprovisioning & Security Triage (Artefact 3)

1. **Immediate security action FIRST:** Because `usr_992` is a terminated contractor with two live browser sessions, **manually deactivate `usr_992` and revoke all active sessions immediately** (Security Priority); do not wait for a SCIM parser hotfix! Have Northbridge export the last 7 days of Entra SCIM failure logs to audit whether any other offboarded users failed deprovisioning.
2. **RFC 7643 / 7644 & `active=false` vs. `DELETE`:** **SCIM 2.0** (`RFC 7643` Core Schema + `RFC 7644` Protocol) standardises user/group lifecycle APIs [[292](../../REFERENCES.md#reference-292), [293](../../REFERENCES.md#reference-293)]. Both **Microsoft Entra ID** and **Okta** deprovision users via **`PATCH /scim/v2/Users/<built-in function id>` setting `"active": false`** rather than hard `DELETE` so audit trails and owned workbooks are preserved while access is revoked [[294](../../REFERENCES.md#reference-294), [289](../../REFERENCES.md#reference-289)]. Patch Kestrel's SCIM `PATCH` parser to handle case-insensitive `op` (`"Replace"`/`"replace"`) and Entra boolean string coercion (`"False"` → `false`) per Microsoft Entra SCIM guidance, immediately revoking active sessions when `active` becomes `false` [[294](../../REFERENCES.md#reference-294), [293](../../REFERENCES.md#reference-293)].

---

## Part 4: Worked Solutions: NIST SP 800-63B-4 Passkeys & Conditional Access (Artefact 4)

1. **NIST SP 800-63B-4 (Final, July 2025 + Syncable Authenticators Supplement):** Elevates **phishing-resistant authenticators** (FIDO2/WebAuthn passkeys and hardware security keys) for AAL2/AAL3 to defeat Adversary-in-the-Middle phishing proxies, and defines how enterprises evaluate WebAuthn **Backup State (`BS`)** and **Backup Eligibility (`BE`)** flags when setting policy on syncable passkeys versus device-bound hardware keys [[295](../../REFERENCES.md#reference-295)].
2. **Conditional Access safety:** Simulate policies first with Microsoft Entra's **`What If`** tool to verify impact without locking users out, and maintain at least two **cloud-only emergency access ("break-glass") accounts** excluded from Conditional Access policies (protected with phishing-resistant FIDO2/hardware MFA and monitored alerting) to prevent permanent tenant lockout [[296](../../REFERENCES.md#reference-296)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Errors Caught in Artefact 5

1. **Catastrophic SAML bypass:** Disabling XML signature verification allows anyone to forge admin assertions; use dual-certificate staging instead [[282](../../REFERENCES.md#reference-282), [288](../../REFERENCES.md#reference-288)].
2. **Tenant lockout hazard:** Enforcing Conditional Access on *All Users* with zero exclusions risks locking out all administrators; always exclude break-glass emergency access accounts and test with `What If` [[296](../../REFERENCES.md#reference-296)].
3. **Unnecessary AD disruption:** Deleting 40 AD groups disrupts unrelated corporate apps; switch Entra's Kestrel app to **App Roles** or **Groups assigned to the application** [[291](../../REFERENCES.md#reference-291)].
4. **Destroys audit trails:** Hard `DELETE` in SCIM can cascade-delete user-owned data and compliance logs; use **`PATCH active=false`** + session revocation [[293](../../REFERENCES.md#reference-293), [294](../../REFERENCES.md#reference-294), [289](../../REFERENCES.md#reference-289)].

### 2. Model Customer Reply (`CASE-2026-3310`)

> *"Hi Northbridge team: thank you for sharing the redacted SAML trace and Entra logs for `CASE-2026-3310`. First, for immediate security, we have manually deactivated `usr_992` and revoked both active sessions, and our identity engineering team is deploying a SCIM `PATCH` compatibility fix today so Entra's `active=false` deprovisioning succeeds automatically (please also check the last 7 days of Entra SCIM failure logs so we can verify no other offboarded users were affected). Second, uploading your new `2026–2029` public signing certificate into Kestrel's dual-certificate trust store has restored production SSO cleanly, and adding `https://stage.kestrel-saas.example/sso/saml/acs` to Entra's Reply URLs will resolve `AADSTS50011` on staging. Third, your VP of Finance (`184` groups) hit Entra ID's `150`-group SAML overage limit (`groups.link`); switching Kestrel's Entra app claim config to emit **Groups assigned to the application** or **App Roles** will restore admin permissions immediately without modifying Active Directory groups."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately separates SAML 2.0 bindings/assertions, `SameSite=None; Secure` browser cookies, Entra group ceilings (`150`/`200`/`1,000`), Keycloak brokering/SLO, SCIM 2.0 lifecycle, and NIST SP 800-63B-4 MFA. | Assumes SAML SSO automatically deprovisions terminated users or confuses `SameSite=Lax` with a SAML signature error. |
| **2. Collect & Verify** | Reads redacted SAML XML (`Recipient`, `Audience`, `Conditions`, `groups.link`), decodes `AADSTS50011`/`750054`/`50010`/`500133`/`50070`/`50071`, audits SCIM `400` logs, and runs Part 6 simulator PASS. | Asks for unredacted live session cookies or skips auditing 7-day SCIM failure logs. |
| **3. Discriminate & Isolate** | Pinpoints un-staged cert cutover, staging Reply URL mismatch, `184 > 150` Entra group overage, `SameSite=Lax` POST drop, and Entra SCIM `"Replace"`/`"False"` parser mismatch. | Advises deleting AD groups or blames Kestrel RBAC corruption for a `groups.link` overage claim. |
| **4. Act, Escalate & Communicate** | Revokes `usr_992` sessions immediately before patching SCIM, uses 3-step dual-cert rollover, protects break-glass accounts + `What If`, catches all 4 AI errors, and writes a clear blame-free reply. | Disables SAML signature checks, excludes zero break-glass accounts from Conditional Access, or waits for a sprint to revoke a terminated user. |
