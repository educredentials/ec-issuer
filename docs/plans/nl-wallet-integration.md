# Issue OB3/ELM credentials via an nl-wallet `award_issuer` (fork of `pid_issuer`) alongside the Impierce ssi-agent

## Context

- **Original request**: replace the Impierce ssi-agent with the nl-wallet issuer using *disclosure-based issuance* (docs: minbzk.github.io/nl-wallet → disclosure-based-issuance).
- **Decision after grilling (3 rounds)**: the nl-wallet `issuance_server` (disclosure-based binary) can only do *pre-authorized* (blind) issuance and cannot start without a WRPRC. The team chose instead to **clone the PID *issuance* flow**: build an **`award_issuer` binary forked from `pid_issuer`** — OIDC4VCI **authorization-code flow with user login** — issuing OB3/ELM awards to a logged-in user. The ssi-agent path **stays** (parallel path; cutover later).
- **Scope includes production readiness**: WPTL registration is a tracked external dependency (we have no WRPAC/WRPRC today); real HSM (PKCS#11, P-256) for signing keys. OpenID4Federation is **out of scope**.
- **Team TODOs (config-driven, not blocking code)**: final vct value(s) and claim schema (drafts exist, see below); HSM model/provisioning details.

## Current architecture (as-is)

- `ec-issuer` (Flask, `educredentials/ec-issuer`) drives Impierce ssi-agent (Unime Core) per ADR003: "Import in Wallet (AwardId)" → create credential + offer via ssi-agent admin API → QR → OIDC4VCI auth-code flow (login via ec-authentication) → events → `ec-notifications`.
- Compose: `real-ssi-agent` (`cr.surf.nl/edubadges-educredentials/vc-service:0.6.0`, built in `vc-service-build/`), plus prism mocks (oidc-auth, awards, converter), `credential-converter` (OB3 ↔ ELM mapper), postgres.

## Verified mechanics (from `ssi/nl-wallet` source, all checked)

- **`pid_issuer`** (`wallet_core/wallet_server/pid_issuer/`, ~330 lines): the template to fork.
  - Config `AuthorizingIssuerSettings { wallet_redirect_uris, IssuerSettings }` (`issuer_common/src/settings.rs:74`).
  - `IssuerSettings` (line 130): `public_url`, `credential_configurations` (data-driven, any vct + `dc+sd-jwt`), `type_metadata` files, **`registration_certificate` — REQUIRED** (line 146; a WRPRC), `wallet_client_ids`, `wptl_trust_anchors`, `issuer_trust_anchors`, `[hsm]` (optional, PKCS#11), `[storage]` (postgres or `memory://`), status lists.
  - Main wiring: `settings.authorizing_issuer_settings.into_authorizing_issuer(hsm, |store| Flow::new(...))` (line 88) + `server::serve(...)`.
  - Its `LoginAuthorizationCodeFlow` + `LoginPage` are demo scaffolding (pick a person from `persons.json`) — exactly the layer to replace with award logic.
- **`AuthorizationCodeFlow` trait** (`lib/openid4vc/src/authorization_code_flow.rs:124`): single `authorize(context) -> Result<AuthorizeOutcome, _>`; `AuthorizeOutcome::RedirectTo(Url)` (external IdP round-trip; callback mechanism is impl-private) or `Authorized(VecNonEmpty<IssuableDocument>, context)` (synchronous). Designed for exactly our use case.
- **4VCI trust**: token endpoint **unconditionally verifies the wallet's WIA** against `wptl_trust_anchors` (`lib/openid4vc/src/issuer.rs:1212`) and requires `client_id` ∈ `wallet_client_ids`. ⇒ *Any* wallet can join **iff** it presents a WIA under a CA we trust + whitelisted client_id (relevant for Unime testing, see Verification).
- **Issuance UX**: wallet starts from a credential-offer link — `eu-eaa-offer://?credential_offer_uri=<issuer>/issuance/credential_offer` (see `tests_integration/src/common.rs::create_pid_credential_offer`); the QR our portal shows.
- **IssuableDocument** (`lib/openid4vc/src/issuable_document.rs`): `{id: uuid, format, attestation_type: vct, attributes: flat IndexMap}`; `Attribute` supports nested Object/Array (SD-JWT claims; `Date`/`Bytes` mdoc-only) ⇒ full OB3 JSON-LD can ride as one embedded object claim alongside flat claims.
- **Prior team work (uncommitted in `ssi/nl-wallet`)**: `wallet_docs/IMPLEMENTATION_PLAN_OB3.md` (vct `https://purl.imsglobal.org/spec/ob/v3p0#OpenBadgeCredential` + OB3 type metadata), `IMPLEMENTATION_PLAN_EDC.md` (vct `urn:epass:credential:elm:learning:1` + flat ELM claims), `IMPLEMENTATION_PLAN_OIDF.md` (out of scope now), `feature-support-analysis.md` (HSM PKCS#11/P-256 production-grade on all servers; SoftHSM2 ships with the dev env; deferred credentials unsupported), `session-report.md` (per-key `private_key_type = "software" | "hsm"`).

## Approach

Build `award_issuer` as a new binary in the nl-wallet workspace, mirroring `pid_issuer`:

1. **Dev mode** (proves pipeline, mirrors the demo login): local login page + award selection from a JSON file (the `persons.json` pattern).
2. **Prod mode**: `AuthorizeOutcome::RedirectTo(<ec-authentication OIDC authorize URL>)` → flow-owned callback route validates the IdP response, looks up the user's award(s) (internal HTTP endpoint on ec-issuer), returns `Authorized(docs)`.
3. Credential configurations for OB3 + EDC/ELM from type-metadata JSON (reuse the prior drafts); vct values stay config, final = team TODO.
4. Dev runs with a **self-signed test WRPRC + test WPTL anchor** (mock registration-certificate tooling exists in nl-wallet test code) so the debug app accepts us; production switches to the real WPTL-registered WRPRC (tracked dependency).
5. Signing keys in HSM (`private_key_type = "hsm"`), per-key, P-256; SoftHSM2 for local tests.

The ssi-agent, its compose service, offer flow and events are **untouched** (parallel path).

## Files to modify / create

**New: `ssi/nl-wallet/wallet_core/wallet_server/award_issuer/`** (fork of `pid_issuer/`)
- `Cargo.toml`, `Dockerfile` (copy pattern), `award_issuer.example.toml` (dev template), `award_issuer.prod.toml.example`.
- `src/main.rs`, `src/server.rs` (forked; drop PID rulebook metadata & recovery codes).
- `src/award/` (new module, replaces `src/pid/`):
  - `auth_code_flow.rs` — `AwardAuthorizationCodeFlow` (dev: login page + award file; prod: ec-authentication redirect + callback).
  - `awards.json` (dev sample data, `persons.json` pattern).
  - `login_page.rs` — fork of `pid/login_page.rs` if dev mode kept (or reuse as-is).
- `ob3_type_metadata.json`, `edc_elm_type_metadata.json` (from prior plan drafts; final vct = TODO).

**Modified**
- `ssi/nl-wallet/wallet_core/Cargo.toml` — add `award_issuer` workspace member.
- `ec-issuer/compose.yaml` — new `award-issuer` service (image, env, optional HSM socket mount, config volume).
- `ec-issuer/src/` — new internal award-lookup endpoint for prod flow + portal QR/offer-URL endpoint (credential-offer link per user/award); config additions in `src/config/config.py`.
- `ec-issuer/docs/src/` — new ADR (supersedes part of ADR003's scope; records parallel-path decision), update `oidc4vci_issuer_agent.md`, `import_in_wallet.md`, `features.md`.

**Reuse (no new code)**
- `issuer_common::settings::{IssuerSettings, AuthorizingIssuerSettings, into_authorizing_issuer}` — all issuer machinery (credential configs, status lists, type metadata, WIA verification).
- `openid4vc::authorization_code_flow::{AuthorizationCodeFlow, AuthorizeOutcome, WalletAuthorizationContext}` — flow trait.
- `openid4vc_server::issuer::{create_authorization_router, create_issuance_router}` — HTTP routes incl. `/.well-known/*`, `/issuance/credential_offer`, PAR, authorize, token, status lists.
- `pid_issuer::{LoginPage, build_login_csp}` — dev login scaffolding (fork, don't reimplement).
- nl-wallet test tooling: mock WRPRC + `hsm_test` (SoftHSM2) for dev/test certs & HSM.
- `credential-converter` OB3↔ELM mapping — claim-mapping reference for the award→`IssuableDocument` adapter.

## External dependencies (tracked, not code)

- **WPTL registration** (WRPAC/WRPRC under a WPTL-registered CA) — gates the *official* Dutch wallet in production. Owner/timeline: **TBD (team)**.
- **HSM provisioning** (model, PKCS#11 library path, key labels for signing + status-list keys) — **TBD**; user will supply.
- **Final vct + claim schema** for OB3/ELM — team TODO (drafts exist).
- **Unime wallet interop data**: its wallet-provider CA (for `wptl_trust_anchors`) and `client_id` (for `wallet_client_ids`), and confirmation it presents a WIA in OIDC4VCI token requests.

## Steps

- [ ] 1. Fork `pid_issuer` → `award_issuer` crate in the nl-wallet workspace; add to `Cargo.toml` members; compiles green (cargo build).
- [ ] 2. Implement `AwardAuthorizationCodeFlow` dev mode (login page + `awards.json`) → `Authorized(docs)`; unit tests (authorize happy path, unknown user, wrong credential kind).
- [ ] 3. OB3 + EDC/ELM type metadata JSON + dev `award_issuer.toml` (self-signed test WRPRC, test WPTL anchor, software keys, `memory://` storage, status list); validate config boots (unit test on settings parsing).
- [ ] 4. E2E with nl-wallet **debug app**: scan credential-offer QR → dev login → award SD-JWT in wallet; verify `/.well-known/openid-credential-issuer`, `/issuance/type_metadata/{vct}`, status list served.
- [ ] 5. `award_issuer` prod mode: ec-authentication `RedirectTo` + callback route; ec-issuer internal award-lookup endpoint (+ unit tests); portal offer-QR endpoint.
- [ ] 6. HSM: switch signing + status-list keys to `private_key_type = "hsm"` (config-only per-key); test against SoftHSM2 locally; provision real HSM keys (blocked on HSM details).
- [ ] 7. Deployment: Dockerfile → image build, compose service, gateway routing (separate origin from ssi-agent/ec-issuer), env config.
- [ ] 8. Unime wallet interop test: add its CA + client_id to config; run full flow with the Unime wallet app (risk: WIA acceptance — see Verification).
- [ ] 9. Production readiness checklist: real WRPRC (WPTL registration), prod config, monitoring/health endpoints, revocation via internal endpoint, docs/ADR.
- [ ] 10. Regression: ssi-agent offer flow untouched and still green.

## Verification

- **Unit**: flow impl (dev + prod callback), award→`IssuableDocument` mapping (incl. empty/no-award case), settings parsing (dev + HSM variants).
- **E2E local**: nl-wallet debug app full loop (QR → login → PIN → card in wallet), mirroring nl-wallet's own integration tests (`tests_integration/tests/` patterns).
- **Multi-wallet**: Unime wallet — verify WIA verification succeeds with its provider CA in `wptl_trust_anchors`; if its WIA chain is not ETSI-119-472 compliant or it doesn't present a WIA, **it cannot complete the flow with a stock issuer** (hard requirement at `issuer.rs:1212`) — escalate as a blocker with fallback: nl-wallet debug app + ssi-agent path for other wallets meanwhile.
- **Status/revocation**: revoke an issued award via the internal revocation endpoint; confirm wallet sees revoked status list entry.
- **Old path**: existing ssi-agent e2e (offer → auth-code → credential) unchanged.
