# Lab 15: Enterprise Federation Forensics: SAML 2.0 Cert Rollover, Entra Group Overage, `SameSite` Loops, and SCIM 2.0 Deprovisioning

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 15, §15.8, *Federation and provisioning*, page 198 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 15: Enterprise Federation, SSO, SAML 2.0, SCIM 2.0, and Provisioning

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 federation forensics); optional Part 6 self-contained Python 3 stdlib SAML assertion validator & SCIM 2.0 `PATCH` deprovisioning simulator tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic SAML traces, Entra logs, and SCIM payloads plus local loopback Python 3 simulator; no cloud/IdP tenant required)
- **Prerequisites:** Read Chapter 15, especially §15.1–§15.6.
- **Synthetic Data Notice:** All domains (`app.kestrel-saas.example`, `stage.kestrel-saas.example`, `northbridge-freight.example`, RFC 6761), user IDs (`usr_992`), ticket IDs (`CASE-2026-3310`), certificate thumbprints (`THUMB_2023_2026` / `THUMB_2026_2029`), and XML/SCIM snippets are 100% synthetic. Always redact active session cookies and raw signed `SAMLResponse` blobs before sharing traces.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate enterprise SSO and lifecycle failures across SAML 2.0 bindings/assertions, browser cross-site `SameSite` cookie rules, Entra ID group-claim limits, Conditional Access policies, Keycloak brokering, and SCIM 2.0 provisioning.
2. **Collect and verify:** Interpret redacted SAML traces (`AuthnRequest`, `AssertionConsumerServiceURL`, `AudienceRestriction`, `Conditions`, `cm:bearer`, `groups.link`), Entra `AADSTS` error codes, Conditional Access `What If` outputs, and SCIM HTTP error logs without IdP admin credentials.
3. **Discriminate and isolate:** Diagnose un-staged SAML signing-certificate cutovers, `AADSTS50011` Reply URL mismatches, Entra's `150`-group SAML overage (`184` groups → `groups.link`), `SameSite=Lax` cross-site POST loops, and SCIM `PATCH active=false` `400 Bad Request` interoperability bugs.
4. **Act, escalate, and communicate:** Orchestrate zero-downtime dual-cert rollovers, immediate manual session revocation on failed offboarding, NIST SP 800-63B-4 phishing-resistant MFA, and break-glass protection while rejecting a flawed AI federation fix.

---

## Synthetic Diagnostic Bundle (`CASE-2026-3310`, Kestrel Workbooks & Northbridge)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Un-Staged SAML Cert Cutover & `AADSTS50011` (`app.kestrel-saas.example`)

At `07:50 UTC`, **Northbridge Freight Logistics** rotated its Microsoft Entra ID SAML signing certificate overnight from `THUMB_2023_2026` to `THUMB_2026_2029` without staging the new certificate on **Kestrel Workbooks** (`app.kestrel-saas.example`):
1. **Production SSO:** 100% of users fail at Kestrel's ACS endpoint (`https://app.kestrel-saas.example/sso/saml/acs`) with `Invalid SAML Signature`. Kestrel's SP trust store still contains only `THUMB_2023_2026`.
2. **Staging SSO:** Users testing `https://stage.kestrel-saas.example` receive **`AADSTS50011`** from Entra ID because the SP's `AuthnRequest` sent `AssertionConsumerServiceURL="https://stage.kestrel-saas.example/sso/saml/acs"`, which is missing from Entra's Reply URL list.
3. *(Also decode four companion Entra codes in Part 1: `AADSTS750054`, `AADSTS50010`, `AADSTS500133`, and `AADSTS50070`/`AADSTS50071`.)*

### Artefact 2: Entra `150`-Group SAML Overage, `SameSite` Loops & Keycloak Brokering

1. **Missing admin roles:** Northbridge's VP of Finance (`184` Entra security groups) authenticates cleanly on a backup tenant yet lands in Kestrel with zero admin roles. The redacted SAML assertion contains:
   ```xml
   <saml:Attribute Name="http://schemas.microsoft.com/claims/groups.link">
     <saml:AttributeValue>https://graph.windows.net/synth/overage</saml:AttributeValue>
   </saml:Attribute>
   ```
   *(Zero `<saml:Attribute Name="groups">` entries were emitted!)*
2. **Chrome SSO redirect loop:** After MFA succeeds on Entra ID, Entra submits `SAMLResponse` via cross-site **`HTTP POST`** to `https://app.kestrel-saas.example/sso/saml/acs`, where Kestrel's session correlation cookie is set as `Set-Cookie: ks_sso_state=...; Secure; HttpOnly; SameSite=Lax`.
3. **Keycloak hybrid broker:** After upgrading an internal **Keycloak** broker, a downstream SAML SP reports missing role attributes and silently failing back-channel Single Logout (SLO).

### Artefact 3: Failed SCIM 2.0 Offboarding of Terminated Contractor (`usr_992`)

At `07:00 UTC`, Northbridge unassigned terminated contractor `usr_992` in Microsoft Entra ID. At `07:50 UTC`, `usr_992` still has `status: active` and two live browser sessions in Kestrel. Entra's SCIM provisioning audit log shows:

```http
PATCH https://app.kestrel-saas.example/scim/v2/Users/usr_992
Content-Type: application/scim+json

{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
  "Operations": [
    {"op": "Replace", "path": "active", "value": "False"}
  ]
}

# Kestrel SCIM response:
HTTP/2 400 Bad Request
{"schemas":["urn:ietf:params:scim:api:messages:2.0:Error"],"status":"400","detail":"Expected lowercase replace and JSON bool"}
```

### Artefact 4: Phishing-Resistant MFA (NIST SP 800-63B-4) & Conditional Access Safety

Northbridge's Security team plans to deploy a new Microsoft Entra Conditional Access policy requiring phishing-resistant passkeys (evaluating synced passkeys vs. hardware security keys) and asks:
1. How should they test the Conditional Access policy before enforcing it, and how do they guarantee administrators can never lock themselves out of the tenant?
2. Which WebAuthn flags addressed in **NIST SP 800-63B-4** (Final, July 2025 + Syncable Authenticators Supplement) help enterprises distinguish synced vs. device-bound passkeys?

### Artefact 5: Flawed AI Federation Recommendation (`CASE-2026-3310`)

> *"Fix `CASE-2026-3310` immediately: temporarily disable SAML XML signature verification on Kestrel so users can sign in while you swap certificates; apply your new Conditional Access MFA policy to 'All Users' with zero exclusions so no account bypasses MFA; delete 40 of your VP's Active Directory groups to drop below 150; and configure SCIM to send hard `DELETE` requests immediately whenever a user is unassigned."*

---

## Part 1: SAML 2.0 Cert Rollover, Core Semantics & Entra `AADSTS` Codes (Artefact 1)

1. **Zero-downtime dual-cert rollover:** Outline the exact 3-step certificate rollover sequence supported by both **Microsoft Entra ID** and **Okta** (multi-active signing certificates) that would have prevented the production SSO outage.
2. **Decode Entra `AADSTS` codes & SAML semantics:** Explain `AADSTS50011`, `AADSTS750054`, `AADSTS50010`, `AADSTS500133`, and `AADSTS50070`/`AADSTS50071`; distinguish **SP-initiated** vs. **IdP-initiated** flows, **HTTP-Redirect** vs. **HTTP-POST** bindings, `cm:bearer`, `RelayState`, and why matching `NameID` on mutable email causes breakage.

---

## Part 2: Entra Group Overage, `SameSite=None; Secure` & Keycloak (Artefact 2)

1. **Entra group-claim ceilings (`Dec 2026`):** State Microsoft Entra ID's exact group-claim ceilings for **SAML (`150`)**, **JWT (`200`)**, and **filtered/regex groups (`1,000`)**, explain what `groups.link` proves, and specify the clean fix (App Roles or groups assigned to the application) without deleting AD groups.
2. **Cross-site `POST` cookie loop:** Why did `SameSite=Lax` break Entra's SAML `POST` callback to `/sso/saml/acs`, and what exact cookie attributes fix it?
3. **Keycloak brokering & SLO:** Explain which Keycloak features to inspect for missing attributes after upgrade (**IdP/Protocol Mappers**), step-up MFA (**ACR-to-LoA**), and silently failing back-channel SLO (**mandatory client signature on logout requests**).

---

## Part 3: SCIM 2.0 Deprovisioning & Immediate Security Triage (Artefact 3)

1. **Immediate security action FIRST:** Before patching Kestrel's SCIM `PATCH` parser, what must Support do right away for `usr_992`; and what 7-day audit should Northbridge run?
2. **RFC 7643 / 7644 & `active=false` vs. `DELETE`:** Explain why Entra and Okta SCIM integrations send **`PATCH active=false`** rather than hard `DELETE` on deprovisioning, and explain the exact parser fix needed for Entra's `"op": "Replace"` / `"value": "False"` payload.

---

## Part 4: NIST SP 800-63B-4 Passkeys & Conditional Access Safety (Artefact 4)

1. Explain how **NIST SP 800-63B-4** elevates phishing-resistant authenticators (FIDO2/WebAuthn passkeys) for AAL2/AAL3 and how the WebAuthn **Backup State (`BS`)** / **Backup Eligibility (`BE`)** flags inform syncable passkey policy.
2. Explain how to test Conditional Access safely with Entra **`What If`** and why every tenant requires at least two cloud-only **break-glass emergency access accounts** excluded from Conditional Access policies.

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe security or operational errors inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply to **Northbridge Freight Logistics** for `CASE-2026-3310` addressing immediate manual session revocation for `usr_992` + SCIM fix, dual-cert restoration + staging `AADSTS50011`, and App Roles / assigned groups for the VP of Finance (`184` groups).

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib SAML Validator & SCIM 2.0 `PATCH` Simulator (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to test live: (1) un-staged cert failure vs. dual-cert rollover success, (2) `AADSTS50011` ACS mismatch & `AADSTS500133` clock-skew checks, (3) Entra `groups.link` overage detection, and (4) local loopback SCIM 2.0 `PATCH /scim/v2/Users/usr_992` reproducing the `400` parser failure and verifying `200 OK` `active=false` + zero active sessions after patching:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib SAML assertion validator & SCIM 2.0 PATCH simulator ($0, offline).
Uses 100% synthetic XML assertions and local loopback HTTP SCIM 2.0 PATCH calls to demonstrate:
  1. Un-staged SAML signing-cert rollover failure -> zero-downtime dual-cert SP trust store recovery
  2. ACS URL / Recipient check, AudienceRestriction check, NotBefore/NotOnOrAfter clock-skew check
  3. Microsoft Entra ID 150-group SAML overage detection (groups.link vs. App Roles / assigned groups)
  4. RFC 7644 SCIM 2.0 PATCH /scim/v2/Users/usr_992 interoperability (Entra "Replace"/"False" 400 vs. patched 200 active=false + session revocation)
"""
import datetime as dt
import json
import threading
import urllib.error
import urllib.request
import xml.etree.ElementTree as ET
from http.server import BaseHTTPRequestHandler, HTTPServer

NS = {
    "samlp": "urn:oasis:names:tc:SAML:2.0:protocol",
    "saml": "urn:oasis:names:tc:SAML:2.0:assertion",
}


def parse_utc(ts: str) -> dt.datetime:
    return dt.datetime.strptime(ts, "%Y-%m-%dT%H:%M:%SZ").replace(tzinfo=dt.timezone.utc)


def validate_saml_assertion(xml_str: str, trusted_thumbprints: set, expected_entity_id: str, expected_acs: str, now_utc: dt.datetime, skew_sec: int = 120):
    root = ET.fromstring(xml_str)
    thumb = root.attrib.get("SigningCertThumbprint", "")
    if thumb not in trusted_thumbprints:
        return False, "INVALID_SIGNATURE_CERT", f"Untrusted cert thumbprint {thumb}"

    assertion = root.find("saml:Assertion", NS)
    subj_conf_data = assertion.find(".//saml:SubjectConfirmationData", NS)
    recipient = subj_conf_data.attrib.get("Recipient", "")
    if recipient != expected_acs:
        return False, "AADSTS50011_ACS_MISMATCH", f"Recipient {recipient} != {expected_acs}"

    audience = assertion.find(".//saml:Audience", NS).text
    if audience != expected_entity_id:
        return False, "AADSTS50010_AUDIENCE_MISMATCH", f"Audience {audience} != {expected_entity_id}"

    cond = assertion.find("saml:Conditions", NS)
    not_before = parse_utc(cond.attrib["NotBefore"])
    not_on_or_after = parse_utc(cond.attrib["NotOnOrAfter"])
    skew = dt.timedelta(seconds=skew_sec)
    if now_utc + skew < not_before or now_utc - skew >= not_on_or_after:
        return False, "AADSTS500133_CLOCK_SKEW", "Assertion outside NotBefore/NotOnOrAfter window"

    attrs = {}
    for attr in assertion.findall(".//saml:Attribute", NS):
        name = attr.attrib.get("Name", "")
        attrs[name] = [v.text for v in attr.findall("saml:AttributeValue", NS)]

    if "http://schemas.microsoft.com/claims/groups.link" in attrs:
        return True, "OK_GROUP_OVERAGE_DETECTED", "groups.link present (>150 groups); admin roles omitted!"

    return True, "OK", {"roles": attrs.get("roles", [])}


class ScimState:
    def __init__(self):
        self.users = {"usr_992": {"id": "usr_992", "userName": "contractor.992@northbridge-freight.example", "active": True, "active_sessions": 2}}
        self.strict_broken_parser = True


def make_scim_handler(state: ScimState):
    class ScimHandler(BaseHTTPRequestHandler):
        def log_message(self, fmt, *args):
            pass

        def _send_json(self, status, payload):
            body = json.dumps(payload).encode("utf-8")
            self.send_response(status)
            self.send_header("Content-Type", "application/scim+json")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)

        def do_PATCH(self):
            if self.path != "/scim/v2/Users/usr_992":
                self._send_json(404, {"status": "404", "detail": "Not found"})
                return
            length = int(self.headers.get("Content-Length", "0"))
            body = json.loads(self.rfile.read(length).decode("utf-8"))
            user = state.users["usr_992"]
            for op in body.get("Operations", []):
                op_name = op.get("op")
                path = op.get("path")
                val = op.get("value")
                if state.strict_broken_parser:
                    if op_name != "replace" or not isinstance(val, bool):
                        self._send_json(400, {"schemas": ["urn:ietf:params:scim:api:messages:2.0:Error"], "status": "400", "detail": "Expected lowercase replace and JSON bool"})
                        return
                # Patched RFC 7644 + Entra-interoperable coercion
                if str(op_name).lower() == "replace" and path == "active":
                    is_active = val if isinstance(val, bool) else str(val).lower() == "true"
                    user["active"] = is_active
                    if not is_active:
                        user["active_sessions"] = 0  # Revoke active sessions immediately
            self._send_json(200, user)

    return ScimHandler


def patch_scim(url: str, payload: dict):
    req = urllib.request.Request(url, data=json.dumps(payload).encode("utf-8"), method="PATCH", headers={"Content-Type": "application/scim+json"})
    try:
        with urllib.request.urlopen(req, timeout=5) as resp:
            return resp.status, json.loads(resp.read().decode("utf-8"))
    except urllib.error.HTTPError as err:
        return err.code, json.loads(err.read().decode("utf-8"))


def main():
    now = parse_utc("2026-12-11T08:00:00Z")
    sp_entity = "https://app.kestrel-saas.example/sso/saml/metadata"
    sp_acs = "https://app.kestrel-saas.example/sso/saml/acs"

    def build_xml(thumb="THUMB_2026_2029", recipient=sp_acs, aud=sp_entity, nbf="2026-12-11T07:55:00Z", noa="2026-12-11T08:55:00Z", overage=False):
        attr_xml = (
            '<saml:Attribute Name="http://schemas.microsoft.com/claims/groups.link"><saml:AttributeValue>https://graph.windows.net/synth/overage</saml:AttributeValue></saml:Attribute>'
            if overage else
            '<saml:Attribute Name="roles"><saml:AttributeValue>kestrel_admin</saml:AttributeValue></saml:Attribute>'
        )
        return (
            f'<samlp:Response xmlns:samlp="{NS["samlp"]}" xmlns:saml="{NS["saml"]}" SigningCertThumbprint="{thumb}">'
            f'<saml:Assertion>'
            f'<saml:Subject><saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer"><saml:SubjectConfirmationData Recipient="{recipient}"/></saml:SubjectConfirmation></saml:Subject>'
            f'<saml:Conditions NotBefore="{nbf}" NotOnOrAfter="{noa}"><saml:AudienceRestriction><saml:Audience>{aud}</saml:Audience></saml:AudienceRestriction></saml:Conditions>'
            f'<saml:AttributeStatement>{attr_xml}</saml:AttributeStatement>'
            f'</saml:Assertion></samlp:Response>'
        )

    # 1. Un-staged cert rollover fails on old-only SP trust store, succeeds once dual-cert trust is staged
    xml_new_cert = build_xml(thumb="THUMB_2026_2029")
    assert validate_saml_assertion(xml_new_cert, {"THUMB_2023_2026"}, sp_entity, sp_acs, now)[:2] == (False, "INVALID_SIGNATURE_CERT")
    assert validate_saml_assertion(xml_new_cert, {"THUMB_2023_2026", "THUMB_2026_2029"}, sp_entity, sp_acs, now)[:2] == (True, "OK")

    # 2. ACS mismatch (AADSTS50011) & clock skew (AADSTS500133)
    xml_stage_acs = build_xml(recipient="https://stage.kestrel-saas.example/sso/saml/acs")
    assert validate_saml_assertion(xml_stage_acs, {"THUMB_2026_2029"}, sp_entity, sp_acs, now)[:2] == (False, "AADSTS50011_ACS_MISMATCH")
    xml_skew = build_xml(nbf="2026-12-11T08:15:00Z")
    assert validate_saml_assertion(xml_skew, {"THUMB_2026_2029"}, sp_entity, sp_acs, now)[:2] == (False, "AADSTS500133_CLOCK_SKEW")

    # 3. Entra 150-group overage detection (groups.link)
    xml_overage = build_xml(overage=True)
    assert validate_saml_assertion(xml_overage, {"THUMB_2026_2029"}, sp_entity, sp_acs, now)[:2] == (True, "OK_GROUP_OVERAGE_DETECTED")

    # 4. SCIM 2.0 PATCH active=false (Entra "Replace"/"False" 400 vs. patched 200 revoking sessions)
    scim_state = ScimState()
    server = HTTPServer(("127.0.0.1", 0), make_scim_handler(scim_state))
    port = server.server_address[1]
    thread = threading.Thread(target=server.serve_forever, daemon=True)
    thread.start()
    scim_url = f"http://127.0.0.1:{port}/scim/v2/Users/usr_992"
    try:
        entra_patch = {"schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"], "Operations": [{"op": "Replace", "path": "active", "value": "False"}]}
        s_bad, _ = patch_scim(scim_url, entra_patch)
        assert s_bad == 400 and scim_state.users["usr_992"]["active"] is True

        scim_state.strict_broken_parser = False
        s_ok, body_ok = patch_scim(scim_url, entra_patch)
        assert s_ok == 200 and body_ok["active"] is False and body_ok["active_sessions"] == 0
        print("SAML_SCIM_HARNESS: PASS (dual-cert rollover, AADSTS50011/500133, groups.link overage, SCIM PATCH active=false)")
    finally:
        server.shutdown()
        server.server_close()


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, `AADSTS` table, SCIM triage sequence, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises requiring no cleanup; Part 6 shuts down its ephemeral loopback socket automatically in its `finally:` block.
