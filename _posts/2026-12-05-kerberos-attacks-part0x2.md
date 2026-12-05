---
title: Kerberos attacks Part 0x02
date: 2026-12-05 00:00:00 +0100
categories:
- Penetration Testing
- Guides
tags:
- PenetrationTesting
- Guides
- ActiveDirectory
- Kerberos
---

### UNCONSTRAINED, CONSTRAINED & RESOURCE-BASED CONSTRAINED DELEGATION <br>

In [Part 0x00](/posts/kerberos-attacks-part0x0/), we followed a Kerberos ticket from the client to the KDC and then to the service. In [Part 0x01](/posts/kerberos-attacks-part0x1/), we looked at AS-REP Roasting and Kerberoasting. Now let's add a second service to the picture. Alice signs in to a web application on `WEBSRV`, and the application queries a database on `DBSRV` using Alice's identity. How does the database know who Alice is when only the web server connects to it?

---

[I. Why Kerberos Delegation Exists](#delegation)<br>
[II. Unconstrained Delegation](#unconstrained)<br>
[III. Constrained Delegation](#constrained)<br>
[IV. Resource-Based Constrained Delegation](#rbcd)<br>
[V. S4U2Self & Protocol Transition](#s4u2self)<br>
[VI. What to Check During an AD Review](#review)<br>
[Conclusion](#conclusion)<br>

---

# I. Why Kerberos Delegation Exists {#delegation}

`WEBSRV` authenticates Alice on the first hop. On the second hop, `DBSRV` sees whichever identity the web application uses to connect. If the application connects as its own service account, database permissions and logs apply to that account. If the application needs `DBSRV` to enforce Alice's permissions, it needs a way to present her identity on the second hop. That's where delegation comes in.

```text
Alice ── authenticates to ──► WEBSRV ── connects as Alice ──► DBSRV
                               frontend                       backend
```

We'll use the same example for all three models. Keep track of the **account running each service**. The SPN identifies the service to Kerberos, while the AD account owns the key the KDC uses to encrypt that service's ticket.

---

# II. Unconstrained Delegation {#unconstrained}

In AD, the `TRUSTED_FOR_DELEGATION` flag (`0x80000` in `userAccountControl`) marks a service account as trusted for unconstrained delegation. If the client and its policies permit delegation, the client can forward a TGT and its session key to `WEBSRV` as part of the authentication exchange. `WEBSRV` can then use those credentials to request service tickets on Alice's behalf. [Microsoft MS-SFU — protocol overview](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-sfu/1fb9caca-449f-4183-8f7a-1a5fc7e7290a)

> **Where does the forwarded TGT come from?** It comes from the client in the delegation exchange. The KDC issues the service ticket for `WEBSRV` separately. Seeing a service ticket for `HTTP/websrv` alone tells you that the KDC issued a ticket for the web service.

If a frontend is compromised, any delegated credentials it holds may expose resources well beyond its intended backend. The blast radius depends on whose credentials were forwarded and what those identities can access. Credential Guard blocks unconstrained Kerberos delegation where it is enabled. [Microsoft Credential Guard considerations](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/considerations-known-issues)

---

# III. Constrained Delegation {#constrained}

With classic Kerberos Constrained Delegation (KCD), the account running `WEBSRV` lists its allowed backends in `msDS-AllowedToDelegateTo`. For example, that list might contain only `MSSQLSvc/dbsrv.example.test:1433`. `WEBSRV` asks the KDC for a service ticket to that backend on Alice's behalf. The KDC checks the request against the frontend's configuration. [Microsoft configuration guide](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/configure-kerberos-delegation-group-managed-service-accounts)

## 1. S4U2Proxy and the Evidence Ticket

In a legitimate **Use Kerberos only** flow, Alice authenticates to `WEBSRV` with a forwardable service ticket. `WEBSRV` authenticates its own request to the KDC and includes Alice's ticket to `WEBSRV` as an *evidence ticket*. The `CNAME-IN-ADDL-TKT` option tells the KDC to use the client identity in that additional ticket. If the checks pass, the new ticket names Alice as the client and the database service as the destination. [Microsoft MS-SFU — S4U2Proxy](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-sfu/bde93b0e-f3c9-4ddf-9f44-e1453be7af5a)

```text
Evidence ticket     Alice → HTTP/websrv.example.test
Backend ticket      Alice → MSSQLSvc/dbsrv.example.test:1433
Requester at KDC    WEBSRV's service account
```

## 2. The Two KCD Modes

| Setting | Where the frontend gets its evidence ticket |
| :--- | :--- |
| **Use Kerberos only** | From the user's Kerberos authentication to the frontend in the normal application flow. |
| **Use any authentication protocol** | The frontend can use S4U2Self to ask the KDC for a ticket to itself on behalf of a user authenticated by the application. |

Both modes use `msDS-AllowedToDelegateTo` for the backend list. **Use any authentication protocol** also sets `TRUSTED_TO_AUTH_FOR_DELEGATION` (`0x1000000`). That setting allows the KDC to issue a forwardable S4U2Self ticket when the user's policy permits delegation. [Microsoft configuration guide](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/configure-kerberos-delegation-group-managed-service-accounts)

---

# IV. Resource-Based Constrained Delegation {#rbcd}

RBCD moves the configuration to the account running the **backend**. With the same two servers, the account behind `DBSRV` decides which frontend principals it trusts. Active Directory stores that policy in `msDS-AllowedToActOnBehalfOfOtherIdentity`. The attribute contains a security descriptor, so its access-control entries identify principals by **SID**. The backend's SPN still identifies the service in the Kerberos request. [Microsoft AD schema](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-ada2/cea4ac11-a4b2-4f2d-84cc-aebb4a4ad405)

```text
Classic KCD    WEBSRV's account lists the SPN for DBSRV.
RBCD           DBSRV's account grants delegation to WEBSRV's SID.
```

## 1. What the KDC Checks

The frontend still uses S4U2Proxy to request a backend ticket. The resource's policy controls permission to delegate, so RBCD can support protocol transition without the classic `TRUSTED_TO_AUTH_FOR_DELEGATION` flag. Acceptance of non-forwardable evidence depends on the KDC's enforcement settings and the user's delegation eligibility. Microsoft also documents a case where classic KCD in **Kerberos only** mode on the same frontend affects RBCD protocol transition. Record the effective settings on the DCs and both service accounts when reviewing a mixed configuration. [Microsoft KCD overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview), [Microsoft RBCD enforcement guidance](https://support.microsoft.com/en-us/servicing/os/windows-server/2020/12/kb4577252-managing-deployment-of-rbcd-protected-user-changes-for-cve-2020-16996)

## 2. The Two Access Checks to Review

Look at the **descriptor inside the RBCD attribute** to see which principals the backend trusts. Then look at the **ACL on the backend's AD object** to see who can change that policy. An empty RBCD attribute tells you the backend has no current RBCD assignment. You still need to review the effective write permissions on the object, including rights inherited from its OU.

---

# V. S4U2Self & Protocol Transition {#s4u2self}

Suppose Alice signs in to the web application using a method that provides no Kerberos service ticket to `WEBSRV`. With **S4U2Self**, `WEBSRV` uses its own TGT to ask the KDC for a service ticket that names Alice as the client and `WEBSRV` as the destination. Alice's TGT and password stay out of that exchange. The KDC includes Alice's authorization data in the new service ticket. [Microsoft MS-SFU — S4U2Self](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-sfu/4a21fe32-a7d8-4eac-950e-86ee1dbc16e8)

> **Read the destination on each ticket.** S4U2Self yields `Alice → WEBSRV`. S4U2Proxy is the separate request for `Alice → DBSRV`. The KDC applies the relevant delegation policy on the second request, and the database still applies its own permissions to Alice.

---

# VI. What to Check During an AD Review {#review}

## 1. Configuration and Impact

1. Record the frontend account, the backend SPN and its owning account, and the business reason for the second hop. For RBCD, record the principals in the resource's delegation descriptor and who can modify it.
2. Review whether privileged users can be delegated. Check **Account is sensitive and cannot be delegated** and **Protected Users** membership, and test compatibility before changing either control. [Microsoft protected accounts guidance](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/how-to-configure-protected-accounts)
3. Check what the backend actually grants the represented user. The same delegation relationship can have very different impact depending on whether the identity can read a single database or administer the host.

## 2. What the Logs Tell You

| Event | What to look for |
| :--- | :--- |
| **5136** on the DC | Changes to `msDS-AllowedToDelegateTo`, `msDS-AllowedToActOnBehalfOfOtherIdentity` or the relevant UAC flags. Configure Directory Service Changes auditing and the appropriate SACLs to collect these events. |
| **4769** on the DC | Service-ticket requests. Compare the account, requesting address, destination service and `Transited Services` field, when populated, with the expected application flow. |
| **4624** on the backend | Successful logon. Check the account, authentication package, logon type and source address where recorded. |

Start with one known-good application request so you know what normal delegation looks like. A `4769` can show successful ticket issuance without the ticket ever being presented to the backend. A matching `4624` shows a logon, while database or application logs tell you what the session actually did. An existing delegation can be used without a new directory change, so a missing `5136` settles very little on its own. [Microsoft audit policy](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration), [4769](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769), [4624](https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4624)

---

# Conclusion {#conclusion}

When you encounter delegation during an AD review, draw the two hops and annotate the account behind each service. With unconstrained delegation, find out which identities can forward credentials to the frontend. With classic KCD, read the backend list on the frontend. With RBCD, read the delegation policy on the backend and check who can change it.

In the next part, we'll open up the **Privilege Attribute Certificate (PAC)** and look at how a service uses the authorization data carried by a ticket.
