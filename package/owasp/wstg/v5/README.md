# OWASP WSTG

Benchmark package for **OWASP WSTG** in the ZeroBias catalog. The OWASP Web Security Testing Guide (WSTG) is a cybersecurity testing resource for web application developers and security professionals. This package holds 107 test cases from a draft of version 5.0, which OWASP is still developing.

## Catalog notes

- Version 5.0 is not a released version. As of December 2026, OWASP's project page says 5.0 is in development and lists v4.2 as the latest version. `index.yml` gives the version as `v5` and the status as `approved`.
- The test codes and names match OWASP's draft checklist of 14 August 2024. The draft has changed since then, so a code here can name a different test in the current draft (for example, `WSTG-ATHN-01`), and the `WSTG-INPV` codes are no longer used there.
- Five test cases have only a title: `WSTG-ATHN-01`, `WSTG-CONF-08`, `WSTG-ERRH-02`, `WSTG-INFO-09` and `WSTG-INPV-03`. In that draft, OWASP had removed `WSTG-CONF-08` and merged the other four into other tests.

## What it covers

| Part | What it is |
|---|---|
| `WSTG-INFO` | Information gathering: fingerprinting, entry points and application mapping (10 tests) |
| `WSTG-CONF` | Configuration and deployment management: infrastructure, HTTP methods, cloud storage and security headers (13 tests) |
| `WSTG-IDNT` | Identity management: roles, registration, provisioning and account enumeration (5 tests) |
| `WSTG-ATHN` | Authentication: default credentials, lockout, passwords and multi-factor authentication (11 tests) |
| `WSTG-ATHZ` | Authorization: directory traversal, privilege escalation, direct object references and OAuth (5 tests) |
| `WSTG-SESS` | Session management: cookies, session fixation, timeout, request forgery and JSON Web Tokens (11 tests) |
| `WSTG-INPV` | Input validation: cross-site scripting, injection, request smuggling and server-side request forgery (20 tests) |
| `WSTG-ERRH` | Error handling: improper error handling and stack traces (2 tests) |
| `WSTG-CRYP` | Weak cryptography: transport security, padding oracle and weak encryption (4 tests) |
| `WSTG-BUSL` | Business logic: data validation, workflow circumvention, file uploads and payments (10 tests) |
| `WSTG-CLNT` | Client-side: DOM-based scripting, cross-origin sharing, clickjacking and browser storage (14 tests) |
| `WSTG-APIT` | API testing: API reconnaissance and GraphQL (2 tests) |

## Official resources

| Resource | Link |
|---|---|
| Benchmark | https://owasp.org/www-project-web-security-testing-guide/ |
| Publisher | https://owasp.org/ |

## Package

| | |
|---|---|
| npm | `@zerobias-org/benchmark-owasp-wstg-v5` |
| Package code | `owasp.wstg.v5.benchmark` |
| Files | `index.yml` (benchmark metadata), `elements/` (107 test case `.yml` files, 102 with a `-background.md`, 101 with an `-acceptanceCriteria.md`, 44 with a `-remediation.md`) |
