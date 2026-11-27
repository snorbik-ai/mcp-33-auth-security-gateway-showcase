# SNORBIK Zero-Trust Access, API Posture & Agent Gateway (`MCP #33` — Showcase)

![GitHub Social Preview](docs/assets/thumbnail.png)

> **Vitrine Publique Officielle — SNORBIK AI Engineering Lab**  
> *Ce dépôt public présente l'architecture, les capacités et les preuves de performance du serveur MCP `#33` (code source propriétaire maintenu en dépôt privé).*

---

## 🎯 Le Problème Résolu

En 2026, les entreprises déploient des applications web et des flottes d'agents IA connectés à leurs APIs, avec 3 risques critiques :
1. **Shadow APIs & endpoints oubliés** exposés sans contrôle d'accès (*OWASP API Security Top 10*).
2. **Faux positifs de blocage** qui redirigent par erreur les visiteurs normaux vers `/login`.
3. **Absence de gouvernance** sur les clés API et accès des agents IA autonomes.

---

## 🛡️ Architecture Unifiée (3 Capacités Intégrées)

### 1. Noyau d'Identité Zero-Trust (`snorbik-auth-sdk` intégré)
* Double Token JWT RFC 7519 (`PyJWT`) avec **rotation à usage unique OAuth 2.1** (anti-rejeu).
* Google OIDC (double vérification + auto-provisioning JIT) & 2FA TOTP RFC 6238 / Email OTP.
* Exportable en package `.whl` indépendant tout en alimentant la passerelle `#33`.

### 2. Douane Passeport Double Mode (`observe` / `enforce`) & Hub Multi-Canaux
* **Mode Observation Passive (`mode="observe"`, `POST /observe`) :** 100 % non-bloquant sur la navigation publique (`OBSERVED_OK`), journalisation dans SQLite WAL isolé sans impact sur le visiteur.
* **Mode Contrôle Strict (`mode="enforce"`) :** Traefik ForwardAuth (`/auth/verify`) et dépendance FastAPI (`require_passport(...)`) validant JWT / RBAC / 2FA / Clés API Agents IA en **< 10 ms**.
* **Hub Multi-Canaux (`web_observe`, `web_form`, `chat_widget`, `whatsapp`, `admin_mcp`) :** filtrage déterministe < 2 ms des PII RGPD et injections avant transmission à un agent Google ADK.

### 3. Diagnostic Défensif de Posture API (3 Modes + Garde-Fou Anti-Faux-Positifs)
* **Vérification légale obligatoire (Art. 323-1 Code pénal) :** preuve de propriété par `/.well-known/snorbik-verify.txt` ou balise `<meta>` avant tout scan distant.
* **3 Modes de Diagnostic :** URL seule (Playwright headless passif : DOM + liens + écoute `fetch`/`XHR`), URL + Endpoints (détection de **Shadow APIs**), ou Endpoints seuls.
* **Scoring OWASP A–F & Activation en 2 Temps :** aucun verrouillage automatique ; déploiement par défaut en **Shadow Mode (`dry_run_observe=True`)** + liste de protection `NEVER_LOCK_PUBLIC_ROUTES` (`/`, `/login`, `/auth`, `/health`, `/assets`).

---

### 4. Architecture Bi-Étage Commerciale : Agent Pilote MCP + Analyste CISO IA (`v2.3`)
* **Étage 1 (Petit Agent Pilote MCP — rapide & déterministe) :** orchestre `verify_site_ownership` ➔ `diagnose_site_posture` ➔ `diagnose_site_access_health` pour collecter un dossier de preuves JSON scellé (zéro hallucination).
* **Étage 2 (Grand Modèle Expert Cybersécurité — `generate_executive_cyber_report`) :** transmet le dossier de preuves à un modèle frontier/expert (Claude Opus, Gemini Pro, ou modèle cybersécurité souverain local tel que Cisco `Foundation-Sec-8B` via Ollama) pour générer le **Rapport Exécutif B2B & Plan de Remédiation prêt à déployer** (Nginx / Traefik / FastAPI), suivi de l'offre de sécurisation clé-en-main via la Passerelle Passeport `#33`.

---

## 🧰 17 Outils MCP Exposés (Architecture Tri-Canal : stdio · CLI · SDK · HTTP)

* **Diagnostic & Posture :** `verify_site_ownership`, `diagnose_site_posture`, `apply_approved_protection_plan`
* **Douane & Passeport :** `auth_gateway_configure_route`, `auth_gateway_verify_passport`, `auth_gateway_register_user`
* **Multi-Canaux & Filtrage :** `observe_channel_event`, `sanitize_and_forward`
* **Gouvernance Agents IA & Audit :** `manage_agent_api_keys` (`issue`/`list`/`revoke`), `diagnose_site_access_health`, `auth_gateway_doctor_audit`, `auth_gateway_install_into_project`
* **Navigation & Santé :** `auth_security_gateway_mcp_get_pipelines`, `auth_security_gateway_mcp_ping`

---

## ✅ Preuves d'Ingénierie (Niveau L4)

* **Architecture :** Clean Architecture / Onion Stricte (1 Fichier = 1 Use Case, `INV-21` sous-packages par rôle).
* **Qualité Code :** 71 fichiers audités, **0 fichier critique (> 350 lignes)** (`MCP #10`), verdict **`READY_FOR_COMMIT_AND_PUSH`** (`MCP #07`).
* **Tests automatisés :** **16/16 tests L4 verts** (JWT OAuth 2.1, Observe/Enforce < 10 ms, Shadow APIs, anti-faux-positifs, FastAPI & stdio JSON-RPC).

---

## ⚖️ Cadre Légal, Éthique & Sécurité Anti-Abus (Démo Publique & B2B)

> **Usage Défensif Uniquement (Art. 323-1 à 323-3 du Code pénal) :** Ce système est strictement conçu pour auditer les applications dont vous êtes propriétaire ou mandaté par écrit.

Pour prévenir tout usage détourné lorsqu'une **interface graphique / démo publique** est exposée :
* **Preuve de propriété obligatoire avant scan :** aucun scan d'un domaine tiers n'est exécuté sans vérification préalable (`/.well-known/snorbik-verify.txt` ou `<meta name="snorbik-site-verification">`).
* **Mode Sandbox Démo isolé :** les visiteurs sans domaine vérifié peuvent tester le rapport sur un environnement bac-à-sable dédié, sans jamais scanner de cible externe.
* **Protection Anti-SSRF & Rate-Limiting :** blocage des plages IP internes/métadonnées cloud et quota strict par utilisateur/IP.
* **Zéro payload offensif :** audit 100 % passif et non destructif (observation navigateur + en-têtes HTTP + contrôle `401/403`).

---

## 🌐 Les 3 Piliers Cybersécurité SNORBIK AI

1. **Zero-Trust Access, API Posture & Agent Gateway (`#33`, cette vitrine)** — Identité, diagnostic OWASP A–F, douane Passeport & hub multi-canaux.
2. **LLM Security Gateway** ([vitrine](https://github.com/snorbik-ai/llm-security-gateway-showcase)) — Pare-feu sémantique anti-injection de prompt & forensic documentaire.
3. **SNORBIK VPS Guardian** — Sentinelle OS & pare-feu réseau automatisé (`iptables` / SSH).

---

*© 2026 SNORBIK AI — Tayier Nimait (AI Forward Deployed Engineer & AI Solutions Engineer)*
