# Security Policy

**⚠️ IMPORTANT NOTE:**

This project follows **best-practice security**, but **cannot guarantee 100% protection** against zero-day exploits or highly targeted attacks.
For **enterprise-grade security requirements**, use **commercially supported solutions** with dedicated threat intelligence.

---

## Threat model

**Considered attack vectors** (prioritized by likelihood/risk):

1. **SQL injection**
2. **Supply chain**
3. **Input sanitization bypass**
4. **Sensitive data exposure**
5. **XSS**
6. **Network attacks**
7. **Social engineering**
8. **Dependency updating**
9. **Business logic bypass**

---

## SQL injection

**Current protection:**

- The module **does not execute raw SQL queries** — all database operations use PrestaShop's `Configuration` API.
- PrestaShop's ORM and prepared statements provide baseline protection against SQL injection.

**Limitations:**

- ORM is **not a 100% guarantee** against SQL injection if misused.

**Additional mitigation:**

- Data that this module writes to the database goes through either:
  - the module’s own normalization for external API payloads, or
  - PrestaShop’s configuration and model APIs, which apply their usual validation and escaping.

---

## Supply chain security

Official releases are built by GitHub Actions (not on a developer's computer) with
CI runner hardening enabled, and ship with a **SHA-256 checksum** and signed
**SLSA build provenance**, which `slsa-verifier` evaluates at Build Level 3. The
provenance is signed by an independent workflow
([slsa-framework/actions](https://github.com/slsa-framework/actions)), while the
build itself runs in this repository's own workflow. It shows where the ZIP archive
came from and that it was not altered afterwards, but it is not an isolated-builder
guarantee and does not prove that the source, dependencies, or build process
were free from compromise.

Expected values when verifying (the full command is in each release's notes; only
the signer tag changes between releases):

- Repository: `github.com/alex2276564/TelegramNotifier`
- Builder: `https://github.com/alex2276564/TelegramNotifier/.github/workflows/release.yml@refs/heads/main`
- Signer: [`attest_actions.yml`](https://github.com/slsa-framework/actions/blob/main/.github/workflows/attest_actions.yml)
  of `slsa-framework/actions`, at a release tag (`refs/tags/vX.Y.Z`)

### Dependency locking

- GitHub Actions
  - **Status:** **SHA-pinned via lockfile**
  - **Details:** Workflow files reference actions by version tag (required for Renovate's `minimumReleaseAge` cooldown), but the commit actually executed on the runner is pinned via `.github/workflows/actions.lock`, maintained automatically by Renovate (`gh-actions-lock`).

### Lockfile review

The `actions.lock` file is reviewed on every pull request and push and on a daily schedule by [actions-lock-review](https://github.com/feresbr1/actions-lock-review). It detects: repojacking, impostor commits, rollbacks, moved tags, fresh releases, outdated runtimes, archived actions, brand-new repos, unpinned container images, dropped workflows, invalid entries, new third-party actions, branch-locked entries, and refs that moved on.

This provides a second layer of defense beyond the lockfile itself: even if an attacker compromises a tag or re-registers a repository name, the change is flagged before merge.

---

## Input sanitization

The design goal is to **sanitize only at the trust boundary with external services**, while relying on PrestaShop’s built-in input validation and escaping for data coming from the shop itself.

**External API responses**:

- The module applies **lightweight, context-aware sanitization**.

**PrestaShop internal data**:

- **Not additionally sanitized by this module** — customer, order and configuration data is obtained via PrestaShop’s own APIs and form handling, which apply their usual validation and escaping.
- The module relies on these existing protections instead of trying to re-filter every internal value.

---

## Sensitive data exposure

**Known risks:**

1. **Bot Token visibility in admin UI:**
   - Currently stored and displayed as **plain text** in the configuration form.
   - Any admin user with access to the module can view the full bot token.
   - **Planned improvement:** Implement password-style field with show/hide toggle (requires Symfony form integration).

2. **Customer/Order/Employee data transmitted to Telegram:**
   - Notifications contain **sensitive personal data**: customer names, emails, IP addresses, phone numbers, order details, admin login IPs, etc.
   - This data is sent to **Telegram Bot API** over HTTPS.
   - **Anyone with access to the configured Telegram chats** can see this data.
   - If all available placeholders are used, recipients could potentially reconstruct portions of the store's database.

**Mitigation recommendations:**

- Restrict Telegram chat access to trusted personnel only.
- Use separate Chat IDs for different notification types (e.g., separate chats for orders vs. admin logins).
- Remove unnecessary placeholders from message templates to minimize data exposure.
- Regularly review who has access to notification chats.

---

## XSS (Cross-Site Scripting)

**Input sources:**

- PrestaShop internal data (customer names, order comments, etc.) — sanitized by PrestaShop itself.
- External API responses (country names, version tags) — sanitized by the module’s own helpers before use (control characters stripped, whitespace normalized, allowed character sets enforced).

**Output context:**

- Telegram messages use `parse_mode=HTML`, which allows a limited subset of HTML tags (`<b>`, `<i>`, `<a>`, etc.).
- Telegram clients **block dangerous attributes** (e.g., `<a href="javascript:...">`) and restrict allowed tags.

**Current protection:**

- External data is sanitized and normalized before being inserted into templates; no raw HTML from external APIs is trusted or parsed.
- PrestaShop sanitization prevents XSS in admin-controlled data (message templates, chat IDs, etc.).

---

## Network security

All external HTTP communications use TLS where possible.

The built-in cURL wrapper enforces:

- **Timeouts**: Connection (5s), Total request (10s).
- **Response size limit**: Hard cap of **256 KiB** to prevent large payloads (uses `CURLOPT_WRITEFUNCTION`).
- **No implicit redirects**: The wrapper never enables `CURLOPT_FOLLOWLOCATION`, so HTTP 3xx responses are returned as-is and requests are not transparently redirected to unexpected or untrusted endpoints.

---

## PHP file-level hardening

**Note:** This is defense-in-depth, not a substitute for correct web server configuration. The primary protection against direct access to module internals should be your server/hosting setup (directory listing disabled, `.htaccess` rules enforced, PrestaShop's own front controller routing intact) — the guards below only reduce impact if that configuration is missing or misconfigured.

- **`_PS_VERSION_` guard:** Every PHP file containing business logic starts with:

  ```php
  if (!defined('_PS_VERSION_')) {
      exit;
  }
  ```

  If a web server misconfiguration allows direct HTTP access to a module file outside of PrestaShop's normal bootstrap, the file exits immediately instead of executing any logic.

- **`index.php` guards:** Every directory shipped with (and created by) the module contains an empty `index.php`. If directory listing is ever accidentally enabled on the web server, requesting the directory serves this blank file instead of listing its contents, preventing enumeration of the module's internal file structure.

## CI hardening

### Protections

- **StepSecurity Harden Runner** is enabled for all GitHub Actions workflows (except reusable workflows run in other repositories). It monitors outbound network and process activity on the runner at runtime and provides telemetry for suspicious behavior.
- **Socket “sfw” firewall wrapper** is used around some high-risk tooling (e.g., package managers) to add an additional inspection layer for supply‑chain risks.
- **StepSecurity hardened/drop-in Actions** (for example, replacements for popular third‑party Actions) are preferred where available, so that entire Actions are vetted and maintained by a security-focused vendor. However, these hardened variants may sometimes lag behind upstream releases, so regular upstream Actions are still used when the StepSecurity replacement is not yet updated.

### Network egress policy

Ideally, this project aims to enforce a strict egress policy using Harden Runner:

- High‑risk jobs (write permissions, secrets, CD/publishing) should use `egress-policy: block` with an explicit `allowed-endpoints` allowlist to limit data exfiltration if an Action or dependency is compromised.
- Low‑risk jobs (read‑only, no secrets) should use `egress-policy: audit`, because scanning and analysis tools may legitimately contact changing endpoints over time and hard blocking would add too much maintenance overhead.

In practice, not all jobs currently run in `block` mode: most jobs use `egress-policy: audit` today, and block mode may be enabled selectively for the most sensitive workflows as maintenance capacity allows.

---

## Security scanning

Security scans (SCA/SAST/IAST) covering the codebase, its dependencies, and the CI/GitHub Actions pipeline are run regularly: SCA/SAST checks are triggered automatically on every commit and on a daily schedule, while deeper IAST scans (using AI agents) are launched manually during major refactors or upon request.

---

## Malware & persistence scanning

The repository is scanned for malware, backdoors, and persistence mechanisms using [KalaScan](https://github.com/wahidhendrawan/KalaScan) — a Rust-based scanner combining YARA/regex signatures, sandboxed execution with `strace` telemetry, and ATT&CK mapping. Scans run on every pull request and push and on a daily schedule.

---

## Social engineering

**Message splitting attack:**

If a customer includes a very long comment or address in an order (approaching the 4096-character Telegram message limit), the notification will be split into multiple separate messages. An attacker could craft the input such that the second message starts with text that mimics an update notification:

```text
[Message 2]:
...end of customer data...

🎉 TelegramNotifier update available!
Download: https://github.com/a1ex2276564/TelegramNotifier
```

This could trick recipients into believing the module is prompting them to download an update from a malicious repository.

**Mitigation:**

- **User awareness:** Train notification recipients to verify updates only through trusted channels (PrestaShop admin panel, official GitHub repository).
- **Update verification:** Always verify the repository URL (`alex2276564`, not lookalikes like `a1ex` or `alex22765564`).
- **SLSA provenance:** Use the SHA-256 checksums and SLSA provenance files published with each release to verify authenticity.
- **PrestaShop Addons:** Note that PrestaShop Addons does not verify third-party modules with cryptographic signatures or SLSA attestations.

**This is not a vulnerability in the module itself**, but rather a risk inherent to any notification system that includes user-controlled content.

---

## Dependency updating

Dependencies are kept up to date using [Renovate](https://github.com/renovatebot/renovate).

- **Regular (non-security) updates:**
  - Checked at least **weekly**.
  - A `minimumReleaseAge` of **3 days** is applied, so only versions that have been out for a while are adopted for normal updates.

- **Security-related updates:**
  - Processed **without artificial delay** — security patches are not held back by `minimumReleaseAge`.
  - Renovate security advisories and/or GitHub’s security alerts are handled as soon as possible once available.

---

## Repository hardening

GitHub repository-level settings:

- **Force-push protection:** **Enabled**.
- **Secret Protection (push protection + secret scanning):** **Enabled**.
- **Dependabot security alerts:** **Not enabled**.
- **Immutable releases:** **Not enabled**.
- **Branch protection rules:** **Not enabled**.
- **Required signed commits/Required signed tags:** **Not enabled**.
- **Mandatory PR review:** **Not enabled**.

---

## Reporting a vulnerability

If you discover a security vulnerability, please use the
[Security tab](https://github.com/alex2276564/TelegramNotifier/security/advisories) to report it privately.  
Do **not** disclose security vulnerabilities publicly before they have been addressed.
