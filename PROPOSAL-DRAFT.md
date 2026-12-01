# Proposal Draft — Role-Based HRM Portal Testing

**To:** Client, "Role-Based HRM Portal Testing" (Freelancer Project 40843857)
**From:** Sun (Freelancer)
**Draft price / timeline:** ₹1,050 / 7 days *(draft figure — to be confirmed before bidding)*
**Live demo:** https://scynun.github.io/hrm-portal-testing-demo/

---

Hi,

I can test role-based permissions across your HRM portal — all 9 roles, from Director/CEO down to the read-only Auditor, against every module: employee records and documents, leave, attendance, recruitment, performance, payroll, reports, system settings, and audit logs.

**How I will work:**

1. **Map the real matrix first.** I confirm your expected permissions per role with you, then test against that policy — not against what the UI happens to show.
2. **Test every permission twice** — once through the UI and once by direct URL/API call. A menu item that is hidden but still reachable by URL is a fail, not a pass.
3. **Initial findings within the first few days**, so your dev team can start fixing early while I finish the edge-case sweep.
4. **Evidence for every fail** — screenshots showing the role, the URL, and the result — plus a consolidated bug and permissions-gap report your dev team can act on directly.

**Edge cases I specifically check:** cross-employee ID guessing (changing one employee ID in the URL to another's), self-approval of leave, export endpoints that bypass list filters, and stale sessions after a role change. These are where real data leaks hide.

**Demo of my approach:** I built a working sample of the deliverables — an interactive 9-role permission matrix, a reproducible 18-case test plan covering all 9 roles and all 10 modules, and a sample permissions-gap report in the exact format you would receive:

https://scynun.github.io/hrm-portal-testing-demo/

The demo matrix and sample findings are clearly marked as samples demonstrating methodology — the real engagement tests your actual portal and reports only real findings.

**Deliverables:** concise reproducible test cases, clear pass/fail results, consolidated bug/permissions-gap report, screenshots for failed steps, and a shareable export.

**Timeline:** 7 days — matrix confirmation and first pass in days 1–3, initial findings report, edge-case sweep in days 4–5, final consolidated report by day 7.

Happy to start as soon as you share test logins for the 9 roles. Let me know if you would like the matrix confirmed against your policy before I begin.

Best regards,
Sun
