# Gerrit++ Privacy Policy

Last updated: 2026-02-12

Gerrit++ is a Chrome extension that provides AI-assisted workflows on Gerrit code review pages. This policy explains what data is processed, for what purposes, and how users can control it.

## 1. Data We Process

Gerrit++ processes the minimum data required to provide AI review functionality:

1. Event and operation data
   - Example: AI review started/completed/failed; draft created/deleted/published/merged/marked.
2. Review context data
   - Example: `change_id`, `revision_id`, file path, line number, draft/comment ID.
3. User identifier
   - Example: user email from Gerrit account context, used for usage aggregation.
4. Local configuration data
   - Example: model settings, prompt settings, timeout/concurrency values stored in extension storage.

## 2. Why We Use Data

We use data only to:

- provide AI review features (draft generation, dashboard display, comment workflows);
- measure usage and quality metrics (adoption, publish rate, false-positive feedback);
- diagnose failures and improve prompts/review strategy.

## 3. Data Transfer and Sharing

- The extension sends telemetry and required review context to configured AI Reviewer backend endpoints.
- We do not sell extension data to advertising platforms.
- We do not use extension data for unrelated personalized advertising.

## 4. Cookies and Authentication

- The extension reads Gerrit cookies (for example `XSRF_TOKEN`) only to call Gerrit APIs legitimately.
- Authentication data is not used for ad tracking and is not shared with unrelated third parties.

## 5. Retention and Security

- Local configuration remains in browser extension storage and can be modified at any time.
- Server-side retention follows the deployment owner's internal compliance policy.
- We follow least-privilege and data minimization principles.

## 6. User Controls

Users can:

- update or clear settings in the extension Options page;
- disable or uninstall the extension to stop future collection;
- contact the maintainers through internal support channels for compliance requests.

## 7. Policy Updates

If data processing behavior changes, this policy will be updated accordingly.

## 8. Contact

For policy questions, contact the Gerrit++ maintainers through internal channels.

