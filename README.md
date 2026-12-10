<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud Identity and Directory Services Banner - Enterprise SSO, CIAM, LDAP, SCIM, MFA, and Open-Source IdPs" width="100%" />
</p>

# 🚀 Awesome Cloud Identity & Directory Services

## Top Cloud Identity & Directory Services Tools Ecosystem



<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?styee=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>



---



# 🚀 Awesome Cloud Identity & Directory Services



> 🌟 A curated directory of leading Cloud Identity & Directory Services, Enterprise Single Sign-On (SSO) & SCIM platforms, Customer Identity (CIAM) providers, and open-source Identity Providers (`Keycloak`, `Authentik`, `ZITADEL`, `Ory Kratos`), LDAP directories (`OpenLDAP`, `FreeIPA`, `LLDAP`), and fine-grained authorization (`OpenFGA`, `SpiceDB`) repositories.



---



## 📌 Overview



Identity has become the primary security perimeter of modern cloud-native and AI-driven enterprises. **Cloud Identity & Directory Services** unify **workforce authentication (SSO & phishing-resistant FIDO2/Passkeys)**, **cloud LDAP/RADIUS directories**, **automated SCIM lifecycle provisioning**, **Customer Identity & Access Management (CIAM)**, and **Zero-Trust adaptive MFA**.



This repository tracks the modern Cloud Identity and Directory Services stack across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise Workforce Identity clouds, B2B/CIAM developer authentication platforms, cloud directories, and adaptive MFA suites (e.g., Microsoft Entra ID, Google Cloud Identity, Oracle Cloud Infrastructure IAM / Identity Domains, Cisco Duo, Okta & Auth0, Ping Identity, JumpCloud, Clerk, WorkOS).

- 🛠️ **Open-Source GitHub Projects**: Self-hosted enterprise Identity Providers (`Keycloak`, `Authentik`, `ZITADEL`, `Ory Kratos`, `Authelia`, `Logto`, `Casdoor`), cloud-native LDAP directories (`OpenLDAP`, `FreeIPA`, `389 Directory Server`, `LLDAP`), Identity-Aware Proxies (`OAuth2 Proxy`, `Pomerium`), and Zanzibar ReBAC authorization engines (`OpenFGA`, `SpiceDB`).



---



## 📑 Table of Contents



- [💡 Core Cloud Identity & Directory Concepts](#-core-cloud-identity--directory-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core Cloud Identity & Directory Concepts



| Concept / Standard | Full Form / Mechanism | Primary Focus |

|:---|:---|:---|

| **SSO Federation Protocols** | `OIDC` (OpenID Connect), `OAuth 2.1`, `SAML 2.0` & `WebAuthn / Passkeys` | 🔐 Decoupling authentication from applications via cryptographic tokens and phishing-resistant hardware/biometric passkeys. |

| **Directory & Lifecycle Sync** | `SCIM 2.0` (System for Cross-domain Identity Management) & `LDAPv3` | 🔄 Automating user creation, group/role mapping, and instant offboarding across cloud SaaS apps and legacy infrastructure. |

| **Zero-Trust AuthZ & IGA** | `RBAC`, `ABAC`, `ReBAC` (Google Zanzibar) & Identity Governance | 🛡️ Enforcing continuous device-trust verification, least-privilege access reviews, and relationship-based permissions at scale. |



---



## 📊 Sector Overview & Market Dynamics



> The global **Identity and Access Management (IAM)** and **Cloud Directory Services** market exceeds **$23 billion+** in 2026 and is projected to surpass **$52 billion by 2033** (**12.5%+ CAGR**), driven by passwordless passkey adoption, B2B SaaS enterprise readiness (SAML/SCIM), and AI agent identity governance.
>
> **Market Structure:** The sector is **moderately concentrated** at the enterprise workforce tier—dominated by hyperscale cloud directories (**Microsoft Entra ID**, **Google Cloud Identity**, **Oracle Identity Domains**) and independent leaders (**Okta / Auth0**, **Cisco Duo**, **Ping Identity**)—while remaining **moderately fragmented** across developer-first CIAM (**Clerk**, **WorkOS**, **Descope**), specialized adaptive MFA, and self-hosted open-source identity infrastructure (**Keycloak**, **Authelia**, **Authentik**, **ZITADEL**, **Ory Kratos**, **OpenFGA**, **LLDAP**).



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud Identity Providers (IdPs), Cloud Directories, CIAM platforms, and MFA suites. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Protocols & Directory Support | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Microsoft Entra ID](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Enterprise cloud identity and access management service powering Microsoft 365, Azure, Conditional Access, and Entra External ID. | OIDC, OAuth 2.0, SAML 2.0, SCIM, Kerberos, Entra Domain Services (LDAP) | **$6/user/month** (Entra ID P1; **$9/user/month** Entra ID P2 with Identity Protection) | **Permanent Free Tier**: Included with Azure/M365 subscriptions (unlimited directory objects & cloud SSO) |

| **[Google Cloud Identity](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Enterprise Identity-as-a-Service (IDaaS) and endpoint management platform uniting Google Workspace, GCP IAM, and Secure LDAP. | OIDC, SAML 2.0, SCIM, Secure LDAP, Context-Aware Access, Titan Security Keys | **$6/user/month** (Cloud Identity Premium; bundled in Google Workspace Business/Enterprise) | **Permanent Free Tier**: **Cloud Identity Free** includes core SSO, MFA, and user management at $0/mo |

| **[Oracle Identity Domains (OCI IAM)](https://oracle.com)** | **~$400B+ Parent Market Cap** (NYSE: ORCL) | 🏛️ Cloud-native IAM foundation integrated into Oracle Cloud Infrastructure providing workforce SSO, CIAM, adaptive MFA, and directory bridge. | OIDC, OAuth 2.0, SAML 2.0, SCIM 2.0, RADIUS, Active Directory/LDAP sync | **$0.015–$0.04/user/month** (Metered across Workforce & Consumer Tiers) | **Permanent Free Tier**: **OCI IAM Free Tier** includes up to **2,000 active workforce/consumer users** free |

| **[Cisco Duo](https://duo.com)** | **~$220B+ Parent Market Cap** (NASDAQ: CSCO; $2.35B acquisition) | 🟢 User-friendly Zero-Trust adaptive Multi-Factor Authentication (MFA), Duo Passport SSO, and device posture health verification. | WebAuthn/Passkeys, FIDO2, OIDC, SAML 2.0, RADIUS, LDAP proxy, biometric push | **$3/user/month** (Duo Essentials; **$6/user/mo** Advantage; **$9/user/mo** Premier) | **Permanent Free Tier**: **Duo Free** covers up to **10 users** forever with MFA & passkeys + **30-day trial** |

| **[Okta (Workforce Identity Cloud)](https://okta.com)** | **~$15B–$20B+ Public Market Cap** (NASDAQ: OKTA) | 🔵 Leading independent enterprise Workforce Identity Cloud offering 7,500+ pre-built SSO/SCIM integrations, Workflows, and IGA. | SAML 2.0, OIDC, OAuth 2.0, SCIM 2.0, LDAP, RADIUS, FastPass passwordless | **$6/user/month** (Starter SSO/MFA; **$17/user/mo** Essentials; **$22+/user/mo** Enterprise) | **No permanent free tier**; **30-day free trial** with full access to SSO, Universal Directory & MFA |

| **[Auth0 (by Okta)](https://auth0.com)** | **~$15B–$20B+ Parent Market Cap** (NASDAQ: OKTA; $6.5B acquisition) | 🔐 Developer-focused Customer Identity and Access Management (CIAM) platform providing extensible Actions, Passkeys, and B2B Organizations. | OIDC, OAuth 2.1, SAML 2.0, WebAuthn/Passkeys, Social Logins, FGA (Fine-Grained AuthZ) | **$35/month** (Essentials for 500 MAUs; Professional **$240/mo**; B2B Essentials **$150/mo**) | **Permanent Free Tier**: Up to **25,000 Monthly Active Users (MAUs)** & unlimited social logins free forever |

| **[Ping Identity](https://pingidentity.com)** | **$2.8B Acquisition Scale** (Thoma Bravo private equity; merged with ForgeRock) | 🔴 Enterprise hybrid & cloud identity platform (PingOne) specializing in high-scale CIAM, fraud detection, and decentralized identity. | OIDC, OAuth 2.0, SAML 2.0, SCIM, LDAP, PingDirectory, Verifiable Credentials | **$3/user/month** (Workforce Essential; CIAM metered per MAU; Enterprise custom-quoted) | **No permanent free tier**; **30-day free trial** of PingOne Cloud Platform |

| **[JumpCloud](https://jumpcloud.com)** | **$2.56B Valuation** ($400M+ raised, Series F unicorn) | 🟩 Open Directory Platform unifying cloud LDAP/RADIUS, SSO, MFA, and cross-OS Device Management (Mac, Windows, Linux) in one console. | Cloud LDAP, Cloud RADIUS, SAML 2.0, OIDC, SCIM, MDM, SSH key & local OS account sync | **$9/user/month** (SSO/Directory; **$13/user/mo** Core Directory; **$19/user/mo** Platform) | **Permanent Free Tier**: Free forever for up to **10 users and 10 devices** with full directory & SSO |


---

## 🛠️ Open-Source GitHub Projects

Self-hosted, sovereign **Identity Providers (IdPs)**, **LDAP directories**, **Identity-Aware Proxies (IAP)**, and **Fine-Grained Authorization (ReBAC / Zanzibar)** engines.

### 🌟 Top Open-Source Repositories (Ranked by Stars)

1. **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers) — 🛡️ CNCF-backed enterprise OpenID Connect (OIDC), OAuth 2.0, and SAML 2.0 Identity and Access Management server with LDAP/AD federation and fine-grained authorization.
2. **[Authelia](https://github.com/authelia/authelia)** [![GitHub stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers) — 🔐 Lightweight, high-performance authentication and authorization server providing 2FA/MFA (WebAuthn, TOTP, Duo) and OIDC SSO for reverse proxies (Nginx, Traefik, Caddy).
3. **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers) — 🧩 Flexible, modern open-source Identity Provider featuring visual authentication flows, SAML/OIDC/LDAP/SCIM support, and outposts for proxy authentication.
4. **[Ory Kratos](https://github.com/ory/kratos)** [![GitHub stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers) — ⚡ Cloud-native, headless user management and authentication system written in Go, supporting Passkeys/WebAuthn, OIDC, social logins, and customizable flows.
5. **[Casdoor](https://github.com/casbin/casdoor)** [![GitHub stars](https://img.shields.io/github/stars/casbin/casdoor?style=social&color=white)](https://github.com/casbin/casdoor/stargazers) — 🌐 UI-first centralized authentication & SSO platform powered by Casbin, supporting OAuth 2.0, OIDC, SAML, CAS, LDAP, and WebAuthn.
6. **[OAuth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy)** [![GitHub stars](https://img.shields.io/github/stars/oauth2-proxy/oauth2-proxy?style=social&color=white)](https://github.com/oauth2-proxy/oauth2-proxy/stargazers) — 🔀 Reverse proxy and static file server that provides authentication using OIDC/OAuth2 providers (Google, GitHub, Keycloak, Entra ID) to validate accounts.
7. **[Logto](https://github.com/logto-io/logto)** [![GitHub stars](https://img.shields.io/github/stars/logto-io/logto?style=social&color=white)](https://github.com/logto-io/logto/stargazers) — 🚀 Developer-friendly Auth0 alternative offering OIDC, OAuth 2.1, SAML, multi-tenancy, RBAC, and ready-to-use sign-in experiences.
8. **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers) — 🏗️ Cloud-native, multi-tenant Identity & Access Management platform with built-in audit trails, Passkeys, OIDC, SAML 2.0, and gRPC/REST APIs.
9. **[SpiceDB](https://github.com/authzed/spicedb)** [![GitHub stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers) — 🔗 Open-source, Google Zanzibar-inspired database system for storing and querying fine-grained, relationship-based access control (ReBAC) permissions.
10. **[LLDAP](https://github.com/lldap/lldap)** [![GitHub stars](https://img.shields.io/github/stars/lldap/lldap?style=social&color=white)](https://github.com/lldap/lldap/stargazers) — 📁 Light LDAP implementation for self-hosted authentication—easy to configure, low resource footprint, and ideal for homelabs and small teams.
11. **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers) — 🛡️ Context-aware, zero-trust Identity-Aware Proxy (IAP) that secures access to internal applications and services without a VPN.
12. **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers) — 🎯 High-performance, flexible CNCF authorization/permission engine built for developers and inspired by Google Zanzibar (created by Auth0/Okta).
13. **[OpenLDAP](https://github.com/openldap/openldap)** [![GitHub stars](https://img.shields.io/github/stars/openldap/openldap?style=social&color=white)](https://github.com/openldap/openldap/stargazers) — 🗂️ The foundational, battle-tested open-source implementation of the Lightweight Directory Access Protocol (LDAPv3).
14. **[FreeIPA](https://github.com/freeipa/freeipa)** [![GitHub stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social&color=white)](https://github.com/freeipa/freeipa/stargazers) — 🐧 Integrated Identity and Authentication solution for Linux/UNIX networked environments combining 389 Directory Server, MIT Kerberos, NTP, and DNS.
15. **[389 Directory Server](https://github.com/389ds/389ds-base)** [![GitHub stars](https://img.shields.io/github/stars/389ds/389ds-base?style=social&color=white)](https://github.com/389ds/389ds-base/stargazers) — 🏢 Enterprise-class, open-source LDAPv3 directory server designed for high-performance, multi-supplier replication, and large-scale deployments.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Identity-Directory-Services&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Identity-Directory-Services&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting and exploring **Awesome Cloud Identity & Directory Services**! 🙏

If you found this repository helpful, please consider:
- ⭐ **Starring** the repository to show your support
- 🍴 **Forking** and contributing new Cloud Identity, Directory, or Open-Source IAM tools
- 📢 **Sharing** it with your team and community
- ☕ **Buying a coffee / Sponsoring** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Please feel free to submit a Pull Request to add new Cloud Identity platforms, update pricing/free-tier details, or include emerging open-source IAM/ReBAC projects.

---

## ⚖️ Disclaimer

Pricing, free-tier limits, and company valuations/market caps are based on publicly available information and may change over time. Always verify current terms directly with the respective vendor.
