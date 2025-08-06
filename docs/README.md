# 🔐 SSO Migration Project – LDAP to SSO

This repository contains all plans, configurations, scripts, and documentation for migrating our company’s authentication from **LDAP** to a modern **Single Sign-On (SSO)** solution using **OIDC** or **SAML** protocols.

---

## 🎯 Objectives

- ✅ Migrate internal applications from LDAP to centralized SSO
- ✅ Improve security with MFA and centralized identity management
- ✅ Ensure a smooth and secure transition with minimal user disruption

---

## 📁 Repository Structure

| Folder/File               | Description                                      |
|--------------------------|--------------------------------------------------|
| `docs/`                  | Migration plan, Keycloak setup, user guides     |
| `configs/`               | Keycloak realm/client exports and environment files |
| `scripts/`               | Bash scripts for testing and exporting configs  |
| `app-checklists/`        | Per-application migration checklists            |
| `logs/`                  | Manual logs or audit trail of migration steps   |
| `README.md`              | Project overview and structure (this file)      |

---

## 📚 Key Docs

- [`docs/SSO_MIGRATION_PLAN.md`](docs/SSO_MIGRATION_PLAN.md) – Full project plan
- [`docs/KEYCLOAK_SETUP.md`](docs/KEYCLOAK_SETUP.md) – Setup guide for Keycloak
- [`app-checklists/checklist-template.md`](app-checklists/checklist-template.md) – Checklist template for migrating each app
- [`docs/ROLLBACK_PLAN.md`](docs/ROLLBACK_PLAN.md) – Emergency rollback instructions

---

## 🔐 Technologies

| Component       | Tool/Standard            |
|----------------|---------------------------|
| IdP            | Keycloak / Okta / Azure AD |
| Protocols      | OIDC (preferred), SAML    |
| LDAP Source    | Company Active Directory  |
| MFA            | Enabled via SSO Provider  |

---

## 📅 Timeline Overview

| Phase               | Status    | Dates (Est.)      |
|---------------------|-----------|-------------------|
| Discovery           | ✅ Done    | Week 1–2          |
| Keycloak Setup      | ✅ Done    | Week 3–4          |
| Pilot Rollout       | 🚧 Ongoing| Week 5–6          |
| Full App Migration  | ⏳ Planned| Week 7–10         |
| Final Cutover       | ⏳ Planned| Week 11–12        |

---

## 👥 Contributors

- **Project Lead**: `Your Name`
- **Security Team**: `Security Contact`
- **DevOps**: `DevOps Engineer`
- **App Teams**: See `app-checklists/`

---

## 📬 Questions?

Feel free to open a GitHub Issue or contact `sso-team@yourcompany.com`.