# Security Policy

## Supported Versions

Only the latest version deployed on `main` ([unicelostandfound.biz.id](https://www.unicelostandfound.biz.id/)) is actively maintained and receives security fixes.

| Version | Supported |
| :--- | :--- |
| `main` (Production) | Yes |
| Older commits / forks | No |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub Issues, discussions, or pull requests.

Instead, report them privately using one of the following channels:

1. **GitHub Security Advisories (Preferred):** Submit a private report at [Security Advisories](https://github.com/farhanbaihaqi20/lostandfound/security/advisories/new).
2. **Email:** Send details to `farhanbaihaqi20@students.unnes.ac.id` with the subject `[SECURITY] UNNES Lost & Found - <short summary>`.

### What to Include

To help us investigate quickly, please include:

- A clear description of the issue and its potential impact.
- Step-by-step instructions or a minimal proof of concept to reproduce it.
- The affected URL, page, or Supabase table/policy if known.
- Screenshots or logs (if relevant).

## Scope

We especially appreciate reports covering:

- Supabase Row Level Security (RLS) bypasses or unauthorized data access (such as leaking hidden Blind Test details, NIM, or phone numbers).
- Authentication or role-escalation issues (accessing `/admin` routes or admin actions as a regular user).
- Tampering with BAST digital signatures, claims, or runner orders.
- Cross-Site Scripting (XSS) or unsafe file upload handling.

## Response Timeline

- **Acknowledgment:** Within 48 hours of receiving your report.
- **Triage & Fix:** We will verify the issue, work on a patch, and keep you updated until it is resolved and deployed.

## Responsible Disclosure

Please test only against your own accounts and data, avoid disrupting the live service, and give us reasonable time to patch the issue before disclosing it publicly.
